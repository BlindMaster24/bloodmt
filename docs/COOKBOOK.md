# bloodmt cookbook

Task-oriented recipes for the public API. For signatures and full descriptions see [GUIDE.md](GUIDE.md).

## Encode and decode generated TL types

```blood
let w = bloodmt.tl.Writer.new()
bloodmt.tl.encode_AuthLogOut(bloodmt.tl.AuthLogOut {}, mut w)
let r = bloodmt.tl.Reader.new(w.buf)
let decoded = bloodmt.tl.decode_AuthLogOut(mut r)?
```

Builders in `bloodmt.auth` return ready-to-send auth payloads:

```blood
let body = bloodmt.auth.send_code("+15551234567", 2040i32, "api-hash")
let sign_in = bloodmt.auth.sign_in("+15551234567", code_hash, Option.Some("12345"))
```

## Wrap a request in an encrypted session packet

```blood
let session = bloodmt.mtproto.Session.new(auth_key, session_id, salt, 0i64)
let sent = bloodmt.mtproto.next_request(mut session, timestamp_ns, body) ?? return
let events = client.receive_events()?
```

`SentRequest` contains the assigned `msg_id` and the encrypted `packet`. Feed `packet` to a transport or use `Client.send_body` to do both in one call.

Batch multiple requests into one container with `next_container(session, timestamp_ns, bodies)`.

## Send an RPC and await the result

```blood
let result = client.rpc(timestamp_ns, body) ?? return
match result {
    .Ok(payload) => { /* decode payload with generated TL codecs */ }
    .Err(err) => {
        let wait = bloodmt.mtproto.flood_wait_seconds(err)
        // handle FLOOD_WAIT or other RPC errors
    }
}
```

`call_over_tcp` provides the same loop directly on a `TcpTransport` + `Session`.

## Persist a session pool and update state

```blood
let pool = bloodmt.mtproto.SessionPool.new(2i32, 2i32)
pool.set_key(2i32, auth_key)
bloodmt.mtproto.save_pool_file("pool.bin", pool)?

let state = bloodmt.updates.UpdatesState { pts: 10i32, qts: 0i32, seq: 1i32, date: 1_700_000_000i32 }
bloodmt.updates.save_state_file("updates.bin", state)?
let restored = bloodmt.updates.load_state_file("updates.bin")? ?? return
```

Keep persisted auth keys and state private; file helpers write with `std.sys.Fs.write_atomic`.

## Compute MTProto 2.0 encrypted payload

```blood
let encrypted = bloodmt.crypto.encrypt_payload(auth_key, plaintext, true) ?? return
let decrypted = bloodmt.crypto.decrypt_payload(auth_key, encrypted.msg_key, encrypted.ciphertext, true) ?? return
```

`encrypt_payload` derives `msg_key` and AES key/IV via `calc_key_iv`; use `client = true` for client-to-server messages and `false` for server-to-client.

## Encrypt with AES-256-IGE or CTR

```blood
let cipher = bloodmt.crypto.ige_encrypt(key, iv, data) ?? return
let plain = bloodmt.crypto.ige_decrypt(key, iv, cipher) ?? return
```

For streaming obfuscated2 traffic use `CtrStream.new(key, iv)` and `stream.apply(chunk)`.

## Obfuscated2 transport

```blood
let random: [u8; 64] = /* 64 random bytes */
let transport = bloodmt.transport.ObfuscatedTransport.connect(addr, port, random)?
let packet = transport.recv_packet()?
transport.close()
```

`ObfuscatedTransport.connect` derives the header, sends it, and uses continuous CTR streams around abridged framing. `bloodmt.ObfuscatedClient` wraps this with a session.

## Run a DH handshake

```blood
let config = bloodmt.auth.HandshakeConfig { server_key_n, server_key_e, nonce, new_nonce, b_bytes }
let (client, first) = bloodmt.auth.handshake_start(config)
```

Feed each decoded server response to `bloodmt.auth.handshake_step(mut client, response)` until the outcome yields `HandshakeResult` with the derived auth key. `perform_handshake(transport, config)` runs the loop over a live `TcpTransport`.

## Advance updates state

```blood
let st = bloodmt.updates.new_updates_state()
match bloodmt.updates.check_pts(st, pts, pts_count) {
    .Apply => bloodmt.updates.advance_pts(mut st, pts),
    .Duplicate => {},
    .Gap => { /* fetch difference via get_difference */ }
}
```

Request difference updates with `bloodmt.updates.get_difference(st.pts, st.date, st.qts)`.

## Test a fake server over loopback

`bloodmt.test.FakeDc` wraps a localhost listener with deterministic auth key, session id, salt and message sequencing:

```blood
let auth = bloodmt.test.test_auth_key(5u8)
let dc = bloodmt.test.FakeDc.bind(auth.view_of(), 42i64, 7i64)?
defer dc.close()
let client = bloodmt.Client.connect(0x7f000001u32, dc.port, auth.clone(), 42i64, 7i64, 0i64)?
defer client.close()
let conn = dc.accept(0x33u8)?
defer conn.close()
let sent = client.send_body(timestamp_ns, body)? ?? return
let req = conn.recv_request()? ?? return
// inspect req.body, then reply:
conn.send_rpc_result(req.message_id, result_bytes)?
```

- Wrap tests in `provide { std.sys.Net.Live }`; use `provide { std.sys.Net.Live, std.tasks.PoolTasks }` and `scope`/`fork` when the client call blocks waiting for multiple server replies (for example `run_difference_loop`).
- `send_rpc_error(req_msg_id, code, message)` wraps an `rpc_error` inside `rpc_result`; `send_pong(msg_id, ping_id)` and `send_new_session_created(first_msg_id, unique_id, salt)` emit service responses.
- For lower-level control see `tests/fake_dc_tests.blood` and `tests/fake_dc_flows_tests.blood`.

## Handle RPC flood waits

```blood
let err = bloodmt.mtproto.RpcCallError { code: 420, message: "FLOOD_WAIT_30" }
assert bloodmt.mtproto.is_flood_wait(err)
assert bloodmt.mtproto.flood_wait_seconds(err) is .Some(30i64)
```

Sleep for the returned duration before retrying; do not retry immediately.

For a complete decision (flood/slowmode waits, server-error backoff, DC
migration, non-retryable errors) use the pure `RetryPolicy`; the caller
owns the clock and the sleep, which keeps the policy deterministic in
tests:

```blood
let policy = bloodmt.mtproto.RetryPolicy {}
match policy.decide(err, attempt, elapsed_ms) {
    .RetryAfter { delay_ms } => { /* sleep delay_ms, then resend */ },
    .MigrateDc { dc_id } => { /* reconnect to dc_id, then resend */ },
    .GiveUp { reason } => { /* surface err to the caller */ },
}
```

Waits beyond `flood_sleep_threshold_s` (default 60s) or `max_delay_ms`
are refused with `GiveUp { reason: .FloodWaitTooLong }` rather than
shortened, so the client never retries into an active flood wait.

## Upload a file in chunks

```blood
let data: Vec<u8> = /* file bytes */
let plan = bloodmt.upload.new_upload_plan(data.view_of()) ?? return
while !plan.complete() {
    let chunk = plan.next_chunk() ?? break
    let body = bloodmt.upload.save_big_file_part(file_id, chunk.part, chunk.total_parts, chunk.bytes.view_of()) ?? return
    // send body through the session/client; advance only after the server accepts the part
    plan.advance()
}
```

For files under 10 MB use `bloodmt.upload.save_file_part(file_id, chunk.part, chunk.bytes.view_of())` instead.

## Download ranges

```blood
let assembler = bloodmt.upload.new_download_assembler(total_size)
let ranges = bloodmt.upload.download_ranges(total_size) ?? return
for i in 0..ranges.len() {
    let r = ranges[i]
    let body = bloodmt.upload.get_file(location, r.offset, r.limit) ?? return
    // send through Client.rpc, decode the result payload:
    let fetched = bloodmt.upload.decode_upload_file(payload.view_of())
    match assembler.apply_fetched(r.offset.to_u64(), fetched) {
        .Chunk(.Accepted { .. }) => {},
        .Redirect { dc_id } => {
            // Fetch from the CDN DC with get_cdn_file using assembler.redirect metadata
        },
        .Chunk(_) => break,
        .Invalid | .InvalidRedirect => break,
    }
    if assembler.complete() { break }
}
let file_bytes = assembler.assemble() ?? return
```

`add_chunk` rejects empty, out-of-range, overlapping and post-completion chunks; `assemble` returns bytes only when the complete `[0, total_size)` range is covered. For CDN redirects, `assembler.redirect` holds `CdnRedirectInfo { dc_id, file_token, encryption_key, encryption_iv, file_hashes }`.

Blocking helpers wrap the whole CDN flow:

```blood
let fetched = bloodmt.upload.fetch_file_once(mut client, ts, location, 0i64, 4096i32, false, true)? ?? return
match fetched {
    .CdnRedirect { file_token, .. } => {
        let chunk = bloodmt.upload.fetch_cdn_file_once(mut client, ts2, file_token.view_of(), 0i64, 4096i32)? ?? return
        match chunk {
            .ReuploadNeeded { request_token } => {
                let hashes = bloodmt.upload.reupload_cdn_file_once(mut client, ts3, file_token.view_of(), request_token.view_of())? ?? return
                // retry fetch after re-upload; hashes carry verification ranges
            }
            .Data { bytes } => {
                // decrypt and insert using the stored redirect metadata:
                let applied = assembler.apply_cdn_chunk(0u64, bytes.view_of())
            }
            .Invalid => {}
        }
    }
    _ => {}
}
```

After all chunks are applied, verify the redirect hashes against the assembled plaintext:

```blood
match assembler.check_cdn_hashes() {
    .Valid => {}, // integrity verified against file_hashes
    .Invalid => { /* reject downloaded content */ }
    .Incomplete | .NoRedirect | .NoHashes => {}
}
```

`verify_file_hash(data, file_hash)` / `verify_file_hashes(data, hashes)` can also verify individual ranges or other byte buffers directly. Alternatively `decrypt_cdn_chunk(info, offset, encrypted)` decrypts a CDN chunk without an assembler; `get_cdn_file` and `reupload_cdn_file` remain available as raw builders with `decode_cdn_file`/`decode_file_hashes`.

## Channel differences

```blood
let channel = bloodmt.tl.InputChannelUnion.InputChannel(bloodmt.tl.InputChannel { channel_id: 111i64, access_hash: 222i64 })
let filter = bloodmt.tl.ChannelMessagesFilterUnion.ChannelMessagesFilterEmpty(bloodmt.tl.ChannelMessagesFilterEmpty {})
let step = bloodmt.updates.fetch_channel_difference_once(mut client, timestamp_ns, channel, filter, pts, 100i32)? ?? return
// or build the request manually and classify with:
let body = bloodmt.updates.get_channel_difference(channel, filter, pts, 100i32) ?? return
let step2 = bloodmt.updates.apply_channel_difference(payload)
```

`ChannelDifferenceStep.Difference { final, pts, timeout, new_messages, other_updates, chats, users }` carries counts and state; `TooLong { pts, .. }` asks you to refresh dialogs/messages and persist the dialog `pts` (the runtime loop does this for you); `Empty` only updates pts/timeout.

## QR login token flow

```blood
let outcome = bloodmt.auth.qr_login_poll(mut client, timestamp_ns, api_id, api_hash, [], password, random_a, 30u32)?
match outcome {
    .Waiting { token, expires } => {
        // render token as QR code (tg://login?token=...), poll again before expires
    }
    .Migrate { dc_id, token } => {
        // reconnect to dc_id, then:
        let done = bloodmt.auth.qr_login_import(mut migrated_client, timestamp_ns, token.view_of(), password, random_a)?
    }
    .PasswordNeeded => {
        // 2FA required: retry with password + random_a, or call check_password_login
    }
    .Done { outcome } => {
        // login complete; use accept_login_token(token) when approving a QR on another device
    }
    .Failed { error } => {}
}
```

## Password recovery

```blood
let req = bloodmt.auth.request_password_recovery()
// send through Client.rpc, then decode the recovery email pattern:
let recovery = bloodmt.auth.decode_password_recovery(payload.view_of()) ?? return
// after receiving the email code:
let check_body = bloodmt.auth.check_recovery_password(code)
let recover_body = bloodmt.auth.recover_password(code)
// or recover with new account.PasswordInputSettings via recover_password(code, Option.Some(settings))
```

## Connect over WSS

```blood
provide {
    std.sys.Net.Live,
    std.sys.Poll.Live,
    std.sys.Clock.Live,
    std.sys.Random.Live,
    std.sys.TlsRoots.Live,
    http.LiteralLookup,
} {
    let auth: Vec<u8> = /* 256-byte auth key */
    let cfg = bloodmt.transport.WssConfig {} // wss:// only, public IPs only, 16 MiB frame cap
    let client = bloodmt.WssClient.connect("wss://api.telegram.org/apiws", auth, session_id, salt, 0i64, [], Option.None, cfg)?
    let rpc = client.rpc(timestamp_ns, bloodmt.updates.get_difference(pts, date, qts).view_of())? ?? return
    client.close()
}
```

`WssTransport.connect` uses the same config. For local loopback tests (or trusted LAN endpoints), set `WssConfig { allow_insecure: true, allow_private_ips: true }`; never enable those defaults for production. `bloodmt.WssClient.close` performs a graceful closing handshake while `WssTransport.abort` closes immediately.

## Reconnect and connect through a DC pool

```blood
let policy = bloodmt.mtproto.ReconnectPolicy.new(3u32, 250u64, 5_000u64, 2u32) ?? return
let pool = bloodmt.mtproto.DcPool.new(2i32, 4i32)
pool.sessions.set_key(2i32, main_key)
pool.sessions.set_key(4i32, media_key)
pool.set_endpoint(bloodmt.mtproto.DcEndpoint.v4(2i32, 0x7f000001u32, 9002u16) ?? return)
pool.set_endpoint(bloodmt.mtproto.DcEndpoint.v4(4i32, 0x7f000001u32, 9004u16) ?? return)
let client = pool.connect_main(session_id, salt, 0i64)? ?? return
// ... use client ...
if !pool.reconnect_client(mut client, 2i32, policy) {
    // all attempts failed; the previous transport stays intact on failed reconnects
}
```

`Client.reconnect(addr, port)` performs one connect-then-swap attempt (preserving session ids/salt/msg state and keeping the old transport alive on failure). `Client.reconnect_with_policy` retries with deterministic delays from `ReconnectPolicy`.

For RPC calls, use `Client.rpc_reconnecting(addr, port, policy, timestamp_ns, body, retry_safe)` or `pool.rpc_reconnecting(mut client, dc_id, policy, timestamp_ns, body, retry_safe)`. Set `retry_safe = true` only for idempotent requests: after response loss the request may already have executed, so unsafe calls return `Disconnected { phase: DisconnectPhase.Response, retry_safe: false, reconnected: ... }` and are never resent automatically; reconcile with updates state before deciding to retry: `bloodmt.updates.unsafe_rpc_next_step(outcome)` returns `RunDifferenceThenDecide` for unknown execution — run `recover_updates` from the persisted state, look for the request's effect in the events, and retry only when it is absent. Connection setup failures (`DcPool.connect_with_policy`) are always safe to retry.

## Fetch dialog and history pages

```blood
let dialogs_body = bloodmt.messages.get_dialogs(0i32, 0i32, peer, 20i32, false, Option.None)
// send via Client.rpc / WssClient.rpc, then decode with bloodmt.tl.decode_MessagesDialogsUnion
let history_body = bloodmt.messages.get_history(peer, 0i32, 0i32, 0i32, 20i32, 0i32, 0i32)
// mark read after processing:
let read_body = bloodmt.messages.read_history(peer, 123i32)
```

`bloodmt.contacts.get_contacts(0i64)` and `bloodmt.channels.get_channels(channels)` follow the same pattern.

## Upload and download files with blocking helpers

```blood
// Upload:
let data: Vec<u8> = /* file bytes */
let plan = bloodmt.upload.new_upload_plan(data.view_of()) ?? return
match bloodmt.upload.upload_file(mut client, timestamp_ns, file_id, mut plan)? {
    .Uploaded { file_id, parts, total_bytes, big } => {},
    .RpcError { part, error } => { /* inspect error.code/message */ },
    .Rejected { part } | .MalformedBool { part } | .NoResponse { part } => {},
    _ => {},
}
// Download (CDN redirect, reupload retry and hash verification handled internally):
let outcome = bloodmt.upload.download_file(mut client, timestamp_ns, location, total_size, 1_048_576u32, false, 3u32)?
match outcome {
    .Downloaded { bytes, mtime, from_cdn } => { /* verified bytes */ },
    .CdnHashInvalid => { /* reject downloaded content */ },
    .CdnReuploadLimit { offset } => { /* retries exhausted */ },
    _ => {},
}
```

`upload_plan_file` accepts an `UploadPolicy` when tuning the small-upload thresholds (`SMALL_UPLOAD_MAX_BYTES`/10 MiB, `SMALL_UPLOAD_MAX_PARTS`/4000 by default); `upload_file` uses the default policy.

## Send edit and delete messages

```blood
let send_body = bloodmt.messages.send_message(peer, "hello", random_id, bloodmt.messages.SendMessageOptions { silent: true })
let edit_body = bloodmt.messages.edit_message(peer, 42i32, Option.Some("edited"))
let delete_body = bloodmt.messages.delete_messages([42i32], true)
let join_body = bloodmt.channels.join_channel(channel)
let leave_body = bloodmt.channels.leave_channel(channel)
let resolve_body = bloodmt.contacts.resolve_username("durov")
let full_user_body = bloodmt.users.get_full_user_by_id(user_id, access_hash)
```

## Log in with phone code (and optional 2FA)

```blood
let outcome = bloodmt.auth.login_with_code(mut client, timestamp_ns, "+15551234567", api_id, api_hash, code, Option.Some("password"), random_a)?
match outcome {
    .Authorized { user_id, access_hash, setup_password_required, .. } => { /* session ready */ },
    .PasswordNeeded { phone_code_hash } => {
        // obtain password then call bloodmt.auth.check_password_login(mut client, timestamp_ns, "password", random_a)
    },
    .SignUpRequired { phone_code_hash, .. } => { /* bloodmt.auth.sign_up(...) */ },
    .CodeSent { info } => { /* request_code only */ },
    .PaymentRequired { .. } => {},
    .Failed { error } => {},
}
```

For a two-step flow call `bloodmt.auth.request_code` first, then `sign_in_with_code` with the returned `info.phone_code_hash`. `random_a` must be fresh random bytes (at least 16, 32+ recommended) whenever a 2FA password is supplied.

## Run a blocking updates loop

```blood
// After a restart, load the persisted runtime and recover missed updates
// from its pts/qts/date/seq; state is saved after every batch.
let mut rt = bloodmt.updates.load_updates_runtime(path)? ?? bloodmt.updates.empty_updates_runtime()
let outcome = bloodmt.updates.recover_updates(mut rt, mut client, timestamp_ns, 32u64, Option.Some(path))?
match outcome.status {
    .Done => {
        // handle outcome.events (ProcessedUpdate values), then persist the
        // runtime itself so per-channel state in rt.channels is kept:
        rt.save(path)?
    },
    .TooLong { pts } => { /* state already advanced to pts and saved; refetch dialogs/messages */ },
    .LimitReached => {},
    .Failed { error } => {},
}
// Channel updates:
// rt.channels holds per-channel pts/timeout; pass save_path to persist after every batch.
let channel_outcome = bloodmt.updates.run_channel_difference(mut rt, mut client, timestamp_ns, 111i64, channel, filter, 100i32, 8u64, Option.Some(path))?
```

## Dispatch typed events to a handler service

```blood
// Build typed events from decoded updates (or map runtime batches with
// bloodmt.events.event_from_processed), filter as data, and provide a
// handler layer whose state is an explicit struct — no capturing closures.
let events = bloodmt.events.build_events(updates)
let filter = bloodmt.events.new_filter()
filter.kinds.push(bloodmt.events.EventKind.NewMessage)
filter.command = Option.Some(std.bytes.of_str("/start"))
let report = provide { MyBot(state) } {
    bloodmt.events.dispatch_events(events, filter)
}
// report.delivered / report.filtered / report.errors / report.stopped
```

## Media, forwarding, search and channel management

```blood
let media_body = bloodmt.messages.send_media(peer, media, "caption", random_id, bloodmt.messages.SendMediaOptions { silent: true })
let fwd_body = bloodmt.messages.forward_messages(from_peer, [10i32], [random_id], to_peer) ?? return
let search_body = bloodmt.messages.search(peer, "needle", filter, 0i32, 0i32, 0i32, 0i32, 20i32, 0i32, 0i32)
let typing_body = bloodmt.messages.set_typing(peer, bloodmt.tl.SendMessageActionUnion.SendMessageTypingAction(bloodmt.tl.SendMessageTypingAction {}))
let dialogs_body = bloodmt.messages.get_peer_dialogs(peers)
let create_body = bloodmt.channels.create_channel("Title", "About", bloodmt.channels.CreateChannelOptions { megagroup: true })
let invite_body = bloodmt.channels.invite_to_channel(channel, users)
let participants_body = bloodmt.channels.get_participants(channel, filter, 0i32, 100i32)
let profile_body = bloodmt.account.update_profile(Option.Some("Ann"), Option.Some("Lee"))
let status_body = bloodmt.account.update_status(true)
```

## Typed RPC calls

```blood
let body = bloodmt.messages.get_history(peer, 0i32, 0i32, 0i32, 20i32, 0i32, 0i32)
match client.rpc_messages_get_history(timestamp_ns, body.view_of())? {
    .Ok(messages) => { /* MessagesMessagesUnion */ },
    .Err(.NoResponse) => {},
    .Err(.RpcError { error }) => { /* error.code/message */ },
    .Err(.MalformedResult) | .Err(.TrailingBytes { .. }) => {},
}
```

The same pattern applies to all `rpc_messages_*`, `rpc_channels_*`, `rpc_contacts_*`, `rpc_users_*`, `rpc_account_*`, `rpc_upload_*` and `rpc_help_*` helpers.

## Chats, contact search and account settings

```blood
let chats_body = bloodmt.messages.get_chats([111i64, 222i64])
let full_chat_body = bloodmt.messages.get_full_chat(111i64)
let common_body = bloodmt.messages.get_common_chats(user, 0i64, 20i32)
let mentions_body = bloodmt.messages.get_unread_mentions(peer, 0i32, 0i32, 20i32, 0i32, 0i32)
let pinned_body = bloodmt.messages.get_pinned_dialogs(0i32)
let settings_body = bloodmt.messages.get_peer_settings(peer)
let title_body = bloodmt.channels.edit_title(channel, "New title")
let blocked_body = bloodmt.contacts.get_blocked(0i32, 50i32)
let search_body = bloodmt.contacts.search("ann", 20i32)
let delete_body = bloodmt.contacts.delete_contacts(users)
let username_body = bloodmt.account.update_username("ann_user")
let pws_body = bloodmt.account.get_password_settings(check_password_srp)
let drafts_body = bloodmt.messages.get_all_drafts()
let save_draft_body = bloodmt.messages.save_draft(peer, "draft")
let scheduled_body = bloodmt.messages.get_scheduled_history(peer)
let search_global_body = bloodmt.messages.search_global("q", filter, 0i32, 0i32, 0i32, offset_peer, 0i32, 20i32)
let counters_body = bloodmt.messages.get_search_counters(peer, filters)
let doc_body = bloodmt.messages.get_document_by_hash(sha256, size, "application/octet-stream")
let hashes_body = bloodmt.upload.get_file_hashes(location, 0i64) ?? return
```

## High-level client helpers and pagination

```blood
let resolved = client.resolve_username_info(timestamp_ns, "durov")?
let sent = client.send_text_message(timestamp_ns, peer, "hello", random_id)?
let edited = client.edit_message_text(timestamp_ns, peer, 42i32, "edited")?
let affected = client.delete_messages_by_id(timestamp_ns, [42i32], true)?

let history = bloodmt.HistoryPaginator.new(peer, 20i32) ?? return
while !history.done {
    let page = history.next_page(mut client, timestamp_ns)?
    // page.messages / page.chats / page.users / page.done
}
let dialogs = bloodmt.DialogPaginator.new(20i32) ?? return
let first_page = dialogs.next_page(mut client, timestamp_ns)?

// Friendly item iterators buffer one page at a time; limit caps the total.
let messages = client.get_messages(peer, 20i32, Option.Some(50u64)) ?? return
let total = messages.collect(mut client, timestamp_ns)?
// total.messages / total.total / total.chats / total.users
let dialog_iter = client.iter_dialogs(20i32) ?? return
let next_dialog = dialog_iter.next(mut client, timestamp_ns)? // Option<DialogUnion>: None when exhausted
let sent_friendly = client.send_message(timestamp_ns, peer, "hello", random_id)?
```

Build/run the offline demo: `blood build bloodmt.examples.demo_flow.main -o demo_flow` then run the binary.

## Parallel multi-part upload over independent client sessions

```blood
let specs: Vec<bloodmt.RpcWorkerSpec> = Vec.new()
specs.push(bloodmt.RpcWorkerSpec { addr: 0x7f000001u32, port: port_a, auth_key: key_a, session_id: 900i64, salt: 17i64, time_offset_seconds: 0i64 })
specs.push(bloodmt.RpcWorkerSpec { addr: 0x7f000001u32, port: port_b, auth_key: key_b, session_id: 901i64, salt: 17i64, time_offset_seconds: 0i64 })
let outcome = bloodmt.parallel_upload_file(specs, data.view_of(), 1024u32, file_id, timestamp_ns)
match outcome {
    .Uploaded { parts, big, .. } => { /* uploaded */ }
    .Failed { worker, part, reason } => { /* retry part */ }
    _ => { /* invalid plan/workers */ }
}
```

Requires `provide { std.sys.Net.Live, std.tasks.Tasks = std.tasks.PoolTasks }` in tests/mains; every spec must use a distinct session id and independent connection.

## Parallel multi-range download with file-reference recovery

```blood
let options = bloodmt.ParallelDownloadOptions {
    refreshed_location: Option.Some(bloodmt.upload.with_file_reference(location.clone(), fresh_reference.view_of()) ?? return),
}
let outcome = bloodmt.parallel_download_file(specs, location, total_size, 1_048_576u32, timestamp_ns, options)
match outcome {
    .Downloaded { bytes, from_cdn, refreshes, .. } => { /* verified bytes */ }
    .Failed { worker, offset, reason } => { /* inspect reason, e.g. .FileReferenceExpired */ }
    _ => { /* invalid workers/arguments, CDN hash failure, incomplete */ }
}
```

Re-read the source message/document to obtain `fresh_reference` before downloading long-lived media; each worker recovers from `FILE_REFERENCE_EXPIRED` once with the refreshed location. CDN redirects are followed automatically and hashes verified before `.Downloaded` is returned.

## Opt-in live test-DC probe

```powershell
$env:BLOODMT_LIVE_TEST_DC = "1"
$env:BLOODMT_LIVE_DC_ADDR = "149.154.167.40"   # test DC endpoint
$env:BLOODMT_LIVE_DC_PORT = "443"              # optional, default 443
$env:BLOODMT_LIVE_SERVER_KEY_N = "<hex RSA modulus>"
$env:BLOODMT_LIVE_SERVER_KEY_E = "<hex RSA exponent>"
blood build bloodmt.examples.live_test_dc.main -o live_test_dc
.\live_test_dc.exe
```

Without `BLOODMT_LIVE_TEST_DC=1` the example prints the disabled notice and never touches the network. The probe is unauthenticated diagnostic tooling for test DCs only.

## Channel/account/contacts operations batch

```blood
let full_body = bloodmt.channels.get_full_channel(channel)
let admin_body = bloodmt.channels.edit_admin(channel, admin_user, admin_rights, Option.Some("mod"))
let log_body = bloodmt.channels.get_admin_log(channel, "join", 0i64, 0i64, 50i32)
let auths_body = bloodmt.account.get_authorizations()
let notify_body = bloodmt.account.get_notify_settings(notify_peer)
let statuses_body = bloodmt.contacts.get_statuses()
let blocked_body = bloodmt.contacts.block(peer, false)
let app_cfg_body = bloodmt.help.get_app_config(0i32)
// Paired typed RPC helpers: client.rpc_channels_get_full_channel, rpc_account_get_authorizations, ...
```

## Address peers by username with the entity cache

```blood
let cache = bloodmt.peer.EntityCache.new()?
// Feed every entity-bearing payload through the funnel:
cache.extend_from_updates(updates)
cache.extend(users, chats)

// Cache-first username resolution (no RPC on a hit):
let resolved = bloodmt.peer.resolve_username_cached(mut client, timestamp_ns, mut cache, "@durov")?
match resolved {
    .Ok(.Some(peer_ref)) => {
        let peer = peer_ref.input_peer()
        // client.send_text_message(timestamp_ns, peer, "hello", random_id)?
    }
    _ => {}
}

// Persist addressing state next to the session and restore after restart:
bloodmt.peer.save_entity_cache_file("entities.bin", cache)?
let restored = bloodmt.peer.load_entity_cache_file("entities.bin")?
// Or one bundle file with the existing session state embedded unchanged:
let bundle = bloodmt.peer.encode_session_bundle(session, cache)
```

Pin channels that have persisted update state (`cache.set_pinned_channels(channel_ids)`) so eviction never drops the access hash needed for `updates.getChannelDifference` after a restart.
