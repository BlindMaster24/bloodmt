# bloodmt guide

Complete public API walkthrough for `bloodmt` on Blood 0.0.26 (TL layer 238). See [GETTING_STARTED.md](GETTING_STARTED.md), [COOKBOOK.md](COOKBOOK.md) and [TESTING.md](TESTING.md) for companion guides.

## 1. TL codecs

`bloodmt.tl` provides binary `Reader` and `Writer` and generated codecs for the pinned schemas.

```blood
let w = bloodmt.tl.Writer.new()
w.write_u32(0x7abe77ecu32)
w.write_i64(42i64)
let r = bloodmt.tl.Reader.new(w.buf)
let ctor = r.read_u32()?
let value = r.read_i64()?
```

- Writers: `write_u8`, `write_u32`, `write_i32`, `write_u64`, `write_i64`, `write_f64`, `write_bytes16`, `write_bytes32`, `write_tl_bytes`, `write_tl_string`, `write_fixed`.
- Readers: `read_u8`, `read_u32`, `read_i32`, `read_u64`, `read_i64`, `read_f64`, `read_bytes16`, `read_bytes32`, `read_tl_bytes`, `read_tl_string` and `remaining` (there is no `read_fixed`; fixed arrays use `read_bytes16`/`read_bytes32`).
- Failures are reported as `bloodmt.tl.TlError { at }`.
- Generated code per constructor: a struct, `encode_<Name>`, `decode_<Name>_after_id` and `decode_<Name>`.
- Codec functions take `mut w: Writer` / `mut r: Reader` and fail with `TlError` on truncated or malformed input.

## 2. Cryptography

### AES
- `bloodmt.crypto.Aes256.new(key)` builds an expanded AES-256 key schedule; `encrypt_block`/`decrypt_block` operate on 16-byte blocks.
- `ige_encrypt(key, iv, data)` / `ige_decrypt(key, iv, data)` implement AES-256-IGE for MTProto payloads.
- `ctr_crypt(key, iv, data)` implements one-shot AES-256-CTR across 16-byte blocks with carry-safe counter increments.
- `ctr_crypt_at(key, iv, offset, data)` applies the AES-256-CTR keystream starting at a byte offset (big-endian counter addition), used for Telegram CDN chunks.
- `CtrStream.new(key, iv)` + `CtrStream.apply(data)` provide continuous streaming CTR encryption for obfuscated2.

### MTProto 2.0
- `calc_key_iv(auth_key, msg_key, client)` derives `MessageKeyIv` (AES key and IV) from the 256-byte auth key.
- `msg_key(auth_key, plaintext, client)` computes the 16-byte message key (direction selects the auth_key slice: client `auth_key[88..120]`, server `auth_key[96..128]`).
- `encrypt_payload(auth_key, plaintext, client)` returns `EncryptedPayload { msg_key, ciphertext }`.
- `decrypt_payload(auth_key, msg_key, ciphertext, client)` reverses it.

### RSA and BigInt
- `mod_pow(base, exp, modulus)` modular exponentiation; `gcd`, `is_probable_prime`, `pollard_rho`, `factor_semiprime`, `mod_inverse`.
- `bigint_from_be`, `bigint_to_be`, `bigint_to_minimal_be` conversions.
- `rsa_encrypt_pkcs1_v15(n, e, width, data, padding)`, `rsa_encrypt_telegram`, `rsa_fingerprint(n_be, e_be)`.
- `constant_time_eq(a, b)` compares byte slices without early exit.

## 3. Auth

### Handshake
- `HandshakeConfig`, `HandshakeClient`, `HandshakeOutcome`, `HandshakeResult`.
- `handshake_start(config)` creates the client and first `req_pq_multi` message.
- `handshake_step(client, response)` advances the state machine through `ResPQ`, server DH params, client DH params and `DhGenOk`.
- `perform_handshake(tcp_transport, config)` runs the handshake over a `TcpTransport` and returns `Option<HandshakeResult>` containing the auth key.
- Exchange helpers: `encode_req_pq_multi`, `decode_res_pq`, `build_pq_inner_data`, `decode_server_dh_params`, `decrypt_server_dh_answer`, `build_client_dh_encrypted`, `encode_set_client_dh_params`, `decode_dh_gen`, `verify_dh_gen`.

### Auth request builders
All return encoded TL payloads ready for wrapping in a session request:
- `get_password()` builds `account.getPassword` (the 2FA SRP parameters request).
- `send_code(phone_number, api_id, api_hash)`
- `sign_in(phone_number, phone_code_hash, phone_code)`
- `sign_up(phone_number, phone_code_hash, first_name, last_name)`
- `resend_code`, `cancel_code`
- `import_bot_authorization(api_id, api_hash, bot_token)`
- `import_authorization(id, bytes)`, `export_authorization(dc_id)`
- `log_out()`, `reset_authorizations()`
- `check_password(srp_id, A, M1)`
- QR/login tokens: `export_login_token(api_id, api_hash, except_ids)`, `import_login_token(token)`, `accept_login_token(token)`; `decode_login_token(data)` returns the typed `AuthLoginTokenUnion` (`AuthLoginToken`, `AuthLoginTokenMigrateTo`, `AuthLoginTokenSuccess`).
- QR login flow: pure `QrLoginState` machine via `qr_login_step(state, event)` (Begin/LoginTokenUpdate -> ExportToken, waiting -> ShowToken, migrate -> ImportToken, `SESSION_PASSWORD_NEEDED` -> CheckPassword), plus blocking drivers `qr_login_once`/`qr_login_poll`/`qr_login_import` returning `QrLoginOutcome` (Waiting/Migrate/PasswordNeeded/Done/Failed); supply password + `random_a` to complete SRP 2FA automatically.
- Password recovery: `request_password_recovery()`, `recover_password(code, new_settings)`, `check_recovery_password(code)`; `decode_password_recovery(data)` returns `AuthPasswordRecovery { email_pattern }`.

### 2FA password helpers
- `bloodmt.crypto.srp_ph1`, `srp_ph2`, `srp_sh` implement Telegram's SH/PH1/PH2 hashing.
- `srp_verifier(password, salt1, salt2, g, p)` computes `v`; `srp_compute_proof(password, salt1, salt2, g, p, srp_B, random_a)` returns `SrpProof { A, M1 }`.
- `srp_generator_ok`, `srp_is_safe_prime`, `srp_validate_params` validate Telegram SRP parameters.
- `bloodmt.auth.parse_account_password`, `password_verifier` and `check_password_request` turn an `account.getPassword` response into an `auth.checkPassword` payload.

## 4. Transports

- `TransportKind`: `Abridged`, `Intermediate`, `RandomizedIntermediate`, `Full`.
- Framing functions: `encode_abridged`/`decode_abridged`, `encode_intermediate`/`decode_intermediate`, `encode_full`/`decode_full`, `crc32`; all reject empty payloads and reserved/invalid length headers.
- `new_stream(kind)`, `push_bytes`, `take_frame` provide incremental parsing with `DecodeStatus` (`Frame { payload, consumed }`, `NeedMore`, `Invalid`).
- `TcpTransport.connect(addr, port, kind)` / `connect_addr(socket_addr, kind)` (IPv4 or IPv6) opens a blocking TCP connection; `send_packet` frames and sends; `recv_packet` returns `RecvStatus` (`Frame`, `Eof`, `Invalid`); `close` closes the socket.
- Obfuscated2: `init_obfuscated2(random, tag)` derives the header and CTR streams; `ObfuscatedTransport.connect(addr, port, random)` / `connect_addr(socket_addr, random)` sends the header and uses abridged framing inside encrypted streams; `send_packet`/`recv_packet`/`close` mirror `TcpTransport`.
- Proxies: `ProxyConfig.socks5(host, port)` / `socks5_auth(host, port, user, pass)` / `http(host, port)` / `http_auth(...)` build validated configs (IP literal or hostname, credentials 1..255 bytes without control characters); `connect_via(config, target, kind)` tunnels to a `ProxyTarget.Ip(socket_addr)` or `ProxyTarget.Domain { host, port }` and returns a `TcpTransport`, keeping any already-tunneled bytes. Handshake codecs (`socks5_greeting`/`socks5_parse_greeting`/`socks5_auth_request`/`socks5_parse_auth`/`socks5_connect_request`/`socks5_parse_connect`, `http_connect_request`/`http_parse_connect`) are pure and fail closed on malformed or refused replies.
- MTProxy: `parse_mtproxy_secret(text)` / `parse_mtproxy_secret_bytes(bytes)` accept plain 16-byte, `dd`-prefixed randomized and `ee`-prefixed fake-TLS secrets (hex or base64/base64url text); `MtProxyTransport.connect(socket_addr, secret, dc_id, random)` sends the secret-derived obfuscated header (signed DC id, negative for media) and frames packets intermediate (plain) or randomized intermediate (`dd`, `send_packet_padded` for explicit padding). Fake-TLS (`ee`) secrets parse and validate but connecting fails closed until the fake-TLS handshake is implemented.
- WSS: `WssTransport.connect(url, extra_headers, protocol, config)` dials `ws://` or `wss://` through `pkg/http` `WsConn`, completes the RFC 6455 upgrade and carries one raw MTProto packet per binary WebSocket message. `WssConfig` sets `allow_insecure` and `allow_private_ips` (both fail-closed `false` by default), connect/IO timeouts (10s/30s), frame/message limits (16 MiB) and `auto_pong` (default `true`). `send_packet` validates non-empty 4-byte-aligned payloads; `recv_packet` skips Opened/Ping/Pong control events, rejects text/empty/misaligned payloads with `Invalid` and returns `Eof` on clean close; `close` performs the closing handshake and `abort` closes immediately. Requires `std.sys.Net`, `Poll`, `Clock`, `Random`, `TlsRoots` and `http.HostLookup` services.

## 5. Session and MTProto messages

- `Session.new(auth_key, session_id, salt, time_offset_seconds)` creates session state.
- `next_request(session, timestamp_ns, body)` assigns message id/seq no, encrypts the body and returns `SentRequest { msg_id, packet }`.
- `next_request_kind(..., content_related)` lets callers control content-relatedness; `next_container` batches multiple bodies inside a container envelope.
- `drain_acks(session, timestamp_ns)` emits a `msgs_ack` for acknowledged server messages.
- `receive_packet(session, packet)` decrypts a server packet and returns `Vec<IncomingEvent>`: `RpcResult`, `RpcError`, `Ack { msg_ids }`, `BadServerSalt`, `BadMsgNotification`, `Pong`, `NewSessionCreated`, `Updates { payload }`, `Other { ctor, payload }`. Containers are flattened into their inner events; TL `Updates` payloads (including short/combined/too-long forms) surface raw for MessageBox feeding, and unrecognized or malformed payloads are preserved as `Other` with constructor id and bytes instead of being dropped, and `bad_server_salt`/`new_session_created` update the session salt.
- `call_over_tcp(tcp, session, timestamp_ns, body)` sends one RPC and waits for its result/error; `Client.rpc` provides the same over a high-level client.
- Helpers: `encode_rpc_result`, `decode_rpc_result`, `encode_rpc_error`, `decode_rpc_error`, `encode_msgs_ack`, `encode_ping`, `encode_pong`, `encode_new_session_created`, `encode_get_future_salts`, `encode_future_salts`, `decode_future_salts`, `pick_salt`, `Session.apply_future_salts`, `encode_server_packet`.
- Message ids and timing: `MsgState`, `next_msg_id`, `next_seq_no`, `adjust_time_offset`, `is_content_related`, `msg_id_seconds`, `msg_id_nanos`.
- Auth key helpers: `auth_key_id`, `aux_hash`, `calc_new_nonce_hash`, `derive_key_iv`, `dh_validate`, `dh_mod_pow`.
- Errors: `RpcCallError` with `flood_wait_seconds` and `is_flood_wait`; `parse_rpc_error(err)` classifies into `ParsedRpcError` (`FloodWait`/`SlowModeWait` with strict decimal seconds, `MigrateDc { dc_id, kind }` for 303 `PHONE/NETWORK/USER/FILE/STATS_MIGRATE_<dc>`, `Auth` for known dead-session 401 messages, `Unauthorized`/`BadRequest`/`Forbidden`/`NotFound`/`Server`/`Other` by code; malformed suffixes fall through to `Other`). `rpc_error_matches(err, pattern)` matches exactly or by trailing-`*` prefix (e.g. `"PHONE_CODE_*"`).
- Retry/flood policy: `RetryPolicy { max_attempts = 3, base_delay_ms = 250, max_delay_ms = 120_000, multiplier = 2, flood_sleep_threshold_s = 60, max_elapsed_ms = 300_000 }` with validated `new(...)`; `decide(err, attempt, elapsed_ms)` is pure (caller owns clock/sleep) and returns `RetryDecision.RetryAfter { delay_ms }`, `MigrateDc { dc_id }` or `GiveUp { reason }` (`NonRetryable`/`FloodWaitTooLong`/`AttemptsExhausted`/`BudgetExhausted`). Server flood/slowmode waits are honored exactly and refused, never shortened, beyond the threshold or per-delay cap; server errors (500/502/503/504) back off exponentially capped at `max_delay_ms`; auth/bad-request/forbidden/not-found are never retried automatically.

## 6. Persistence and DC options

- `encode_session_state`/`decode_session_state`, `save_session_file`/`load_session_file`.
- `SessionPool.new(main_dc, media_dc)`, `set_key`, `auth_key`, `has_key`, `download_dc`, `upload_dc`; binary `encode_pool`/`decode_pool` and file helpers `save_pool_file`/`load_pool_file`.
- DC tables: `production_dc(dc_id)`, `test_dc(dc_id)`, `default_dc(dc_id, test_mode)`, `all_production()` returning `DcOption`.
- Session store (`bloodmt.session`): `SessionData { pool, home, session, updates }` is the conversion hub; `SessionStore.memory()` / `SessionStore.file(path)` / `SessionStore.sqlite(path)` persist it via `save`/`load`/`clear` (`needs { std.sys.Fs }`, corrupt or empty store loads as `None`). The on-disk envelope is versioned (magic, version, tagged sections for pool/home/session/updates) with a SHA-256 integrity checksum; decoding is fail-closed on any corruption. `export_string`/`import_string` use the string-session form `bloodmt1:` + base64url-no-pad of the envelope. `export_telethon_string`/`import_telethon_string` interoperate with Telethon's format (`1` + urlsafe-base64 of dc id, IPv4, port, 256-byte key; home DC only, IPv6 strings rejected). Session files and strings contain auth keys — protect them as credentials.
- Session store (`bloodmt.session`): `SessionData { pool, home, session, updates }` is the conversion hub; `SessionStore.memory()` / `SessionStore.file(path)` persist it via `save`/`load`/`clear`/`exists` (`needs { std.sys.Fs }`, corrupt or empty store loads as `None`). The on-disk envelope is versioned (magic, version, tagged sections for pool/home/session/updates) with a SHA-256 integrity checksum; decoding is fail-closed on any corruption. `export_string`/`import_string` use the string-session form `bloodmt1:` + base64url-no-pad of the envelope. `export_telethon_string`/`import_telethon_string` interoperate with Telethon's format (`1` + urlsafe-base64 of dc id, IPv4, port, 256-byte key; home DC only, IPv6 strings rejected). Session files and strings contain auth keys — protect them as credentials.
- Runtime helpers: `DcEndpoint { dc_id, addr, port }` (`from_option(option)` parses dotted IPv4 hosts); `DcPool { sessions, endpoints }` with `set_endpoint`/`set_option`/`endpoint`, `connect(dc_id, ...)`, `connect_main`/`connect_download`/`connect_upload` returning `Option<Client>`, and `reconnect_client(client, dc_id, policy)`; `ReconnectPolicy { max_attempts = 3, base_delay_ms = 250, max_delay_ms = 8_000, multiplier = 2 }`, `new(...)` validation, and `delay_for_attempt(attempt)` returning `Option<u64>` (attempt 1 immediate, exponential capped, max 24h). `DcPool.new(main_dc, media_dc)`, `DcPool.connect_with_policy(dc_id, session_id, salt, time_offset_seconds, policy)` and `DcPool.rpc_reconnecting(...)` provide pooled setup retries and reconnect-aware RPC.
- Session store (`bloodmt.session`): `SessionData { pool, home, session, updates }` is the conversion hub; `SessionStore.memory()` / `SessionStore.file(path)` persist it via `save`/`load`/`clear` (`needs { std.sys.Fs }`, corrupt or empty store loads as `None`). The on-disk envelope is versioned (magic, version, tagged sections for pool/home/session/updates) with a SHA-256 integrity checksum; decoding is fail-closed on any corruption. `export_string`/`import_string` use the string-session form `bloodmt1:` + base64url-no-pad of the envelope. `export_telethon_string`/`import_telethon_string` interoperate with Telethon's format (`1` + urlsafe-base64 of dc id, IPv4, port, 256-byte key; home DC only, IPv6 strings rejected). Session files and strings contain auth keys — protect them as credentials.
- Runtime helpers: `DcEndpoint { dc_id, ip, port }` with validated `DcEndpoint.v4(dc_id, addr_bits, port)` / `v6(dc_id, addr, port)` constructors, `is_ipv6()` and `socket_addr()`; `from_option(option)` parses IPv4 or IPv6 literal hosts (IPv6 optionally bracketed) and rejects hostnames, malformed and unspecified addresses; `DcPool { sessions, endpoints }` with `set_endpoint`/`set_option`/`endpoint`, `connect(dc_id, ...)`, `connect_main`/`connect_download`/`connect_upload` returning `Option<Client>`, and `reconnect_client(client, dc_id, policy)`; `ReconnectPolicy { max_attempts = 3, base_delay_ms = 250, max_delay_ms = 8_000, multiplier = 2 }`, `new(...)` validation, and `delay_for_attempt(attempt)` returning `Option<u64>` (attempt 1 immediate, exponential capped, max 24h). `DcPool.new(main_dc, media_dc)`, `DcPool.connect_with_policy(dc_id, session_id, salt, time_offset_seconds, policy)` and `DcPool.rpc_reconnecting(...)` provide pooled setup retries and reconnect-aware RPC.

## 7. Updates

- `UpdatesState { pts, qts, seq, date }`, `new_updates_state()`.
- Ordering checks: `check_pts(state, pts, pts_count)` returns `PtsCheck`; `check_seq(state, seq)` returns `SeqCheck`; `advance_pts`, `advance_seq`, `advance_date` update state.
- Persistence: `encode_state`/`decode_state` and `save_state_file`/`load_state_file`; decoding rejects negative pts/qts/seq/date (`updates_state_valid`), and `updates_state_seeded` tells a resumable position from the all-zero seed.
- Request builders: `bloodmt.updates.get_state()` and `get_difference(pts, date, qts)`.
- Difference application: `apply_difference(state, payload)` classifies `updates.differenceEmpty/Difference/DifferenceSlice/DifferenceTooLong` into `DifferenceStep` (`TooLong { pts, state }` already carries the advanced pts to persist); `fetch_difference_once(client, timestamp_ns, state)` and `run_difference_loop(client, timestamp_ns, state, max_steps)` drive `getDifference` over a client.
- Channel difference: `get_channel_difference(channel, filter, pts, limit, force = false)` builds the request; `fetch_channel_difference_once(client, timestamp_ns, channel, filter, pts, limit, force = false)` sends it through `Client.rpc`; `apply_channel_difference(payload)` returns `ChannelDifferenceStep.Empty/TooLong/Difference/Invalid` with pts, timeout, final flag and message/chat/user counts (`TooLong.pts` is the dialog pts to persist, also exposed via `dialog_pts`).
- Difference application: `apply_difference(state, payload)` classifies `updates.differenceEmpty/Difference/DifferenceSlice/DifferenceTooLong` into `DifferenceStep`; `fetch_difference_once(client, timestamp_ns, state)` and `run_difference_loop(client, timestamp_ns, state, max_steps)` drive `getDifference` over a client.
- MessageBox sequencing: `new_message_box(state, now_ms)` / `message_box_from_runtime(rt, now_ms)` create the pure `MessageBox` state machine (explicit monotonic `now_ms` clock). `feed_updates(updates, now_ms)` and `feed_updates_payload(bytes, now_ms)` apply socket `Updates` with batch sorting by `pts - pts_count`, duplicate dropping, 0.5s possible-gap buffering (`POSSIBLE_GAP_TIMEOUT_MS`) and `seq`/`seq_start` checks; `feed_own_updates`/`feed_affected_history` run own RPC results through the same pts machinery flagged `own`, so later socket copies dedupe. Outcomes carry applied `MessageBoxEvent`s, `needs_difference` entries (account/secret/channel, already marked getting difference) and `next_deadline_ms`; `check_deadlines(now_ms)` expires possible gaps and the 15-minute silence deadline (`NO_UPDATES_TIMEOUT_MS`), `begin_difference`/`end_difference`/`set_state` bracket difference fetching, and `sync_runtime(rt)` writes state back for persistence. Applied `MessageBoxEvent`s also carry the raw TL `update` (when decoded from an Update object) so typed dispatch does not lose callback/inline updates.
- Channel difference: `get_channel_difference(channel, filter, pts, limit, force = false)` builds the request; `fetch_channel_difference_once(client, timestamp_ns, channel, filter, pts, limit, force = false)` sends it through `Client.rpc`; `apply_channel_difference(payload)` returns `ChannelDifferenceStep.Empty/TooLong/Difference/Invalid` with pts, timeout, final flag and message/chat/user counts.
- MessageBox sequencing: `new_message_box(state, now_ms)` / `message_box_from_runtime(rt, now_ms)` create the pure `MessageBox` state machine (explicit monotonic `now_ms` clock). `feed_updates(updates, now_ms)` and `feed_updates_payload(bytes, now_ms)` apply socket `Updates` with batch sorting by `pts - pts_count`, duplicate dropping, 0.5s possible-gap buffering (`POSSIBLE_GAP_TIMEOUT_MS`) and `seq`/`seq_start` checks; `feed_own_updates`/`feed_affected_history` run own RPC results through the same pts machinery flagged `own`, so later socket copies dedupe. Outcomes carry applied `MessageBoxEvent`s, `needs_difference` entries (account/secret/channel, already marked getting difference) and `next_deadline_ms`; `check_deadlines(now_ms)` expires possible gaps and the 15-minute silence deadline (`NO_UPDATES_TIMEOUT_MS`), `begin_difference`/`end_difference`/`set_state` bracket difference fetching, and `sync_runtime(rt)` writes state back for persistence.

## 8. High-level clients

```blood
let client = bloodmt.Client.connect(addr, port, auth_key, session_id, salt, time_offset_seconds)?
let sent = client.send_body(timestamp_ns, body)?
let events = client.receive_events()?
client.close()
```

- `bloodmt.Client` uses `TcpTransport` with abridged framing.
- `bloodmt.ObfuscatedClient` uses `ObfuscatedTransport` (connect takes a 64-byte `random` array).
- `bloodmt.WssClient.connect(url, auth_key, session_id, salt, time_offset_seconds, extra_headers, protocol, config)` pairs a `Session` with `WssTransport` and exposes `send_body`, `receive_events`, `rpc` and `close`; it needs the same host services as `WssTransport`.
- All three expose `send_body`, `receive_events`, `rpc` and `close`. `rpc(timestamp_ns, body)` waits for the matching `RpcResult`/`RpcError` (up to 32 packets) and returns `Option<Result<Vec<u8>, RpcCallError>>` on plain TCP, obfuscated2 and WebSocket alike.
- `bloodmt.tl_layer()` returns the pinned layer (`238`).
- `bloodmt.tl_layer()` returns the pinned layer (`237`).

## 9. Upload and download helpers

`bloodmt.upload` provides pure transfer planning plus TL builders:

- Sizing: `DEFAULT_PART_SIZE` (512 KiB), `MIN_PART_SIZE` (1 KiB), `MAX_PART_SIZE` (512 KiB), `MAX_DOWNLOAD_LIMIT` (1 MiB), `DOWNLOAD_ALIGN` (4 KiB), `BIG_UPLOAD_MAX_PARTS` (4,000,000), `valid_part_size(part_size)`. `new_upload_plan(data, part_size = DEFAULT_PART_SIZE)` and `download_ranges(total_size, chunk_size = MAX_DOWNLOAD_LIMIT)` default their sizing arguments; `get_file(..., precise = false, cdn_supported = false)` likewise.
- Parts: `split_parts(data, part_size)`, `join_parts(parts)`, `join_parts_checked(parts, total_size)`.
- Sequential upload: `new_upload_plan(data, part_size)` returns `UploadPlan`; `total_parts`, `next_chunk` (returns `UploadChunk { part, total_parts, bytes }`), `advance`, `complete`.
- Download: `download_ranges(total_size, chunk_size)` returns aligned `DownloadRange { offset, limit }` entries covering the file.
- Builders: `save_file_part(file_id, part, bytes)`, `save_big_file_part(file_id, part, total_parts, bytes)`, `get_file(location, offset, limit, precise, cdn_supported)`; all validate bounds and return `None` on invalid arguments.
- Response decoding: `decode_upload_file(data)` returns `FetchedFile.Data { bytes, mtime }`, `FetchedFile.CdnRedirect { dc_id, file_token, encryption_key, encryption_iv, file_hashes }` or `FetchedFile.Invalid`.
- Download assembly: `new_download_assembler(expected_size)` returns `DownloadAssembler { expected_size, received, chunks, redirect }`; `complete`, `missing_bytes`, `add_chunk(offset, bytes)` (returns `DownloadChunkResult`), `set_redirect`, `apply_fetched(offset, fetched)` (returns `DownloadApplyResult`), and `assemble()` which returns the contiguous file bytes only when every byte of `expected_size` is covered.
- CDN metadata and responses: `CdnRedirectInfo.is_valid()`; `get_cdn_file(file_token, offset, limit)` and `reupload_cdn_file(file_token, request_token)` builders; `decode_cdn_file(data)` returns `CdnFileResponse.Data`, `ReuploadNeeded` or `Invalid`; `decode_file_hashes(data)` decodes strict `Vector<FileHash>` responses.
- CDN hash verification: `verify_file_hash(data, file_hash)` compares one range with SHA-256 in constant time; `verify_file_hashes(data, hashes)` verifies a non-empty list (fail-closed on empty); `DownloadAssembler.check_cdn_hashes()` returns `CdnHashCheck.Valid/Invalid/Incomplete/NoRedirect/NoHashes` using stored redirect `file_hashes` on the assembled plaintext.
- Transfer orchestration: `upload_plan_valid(plan)`, `UploadPlan.total_bytes`, `UploadPlan.needs_big(policy)`, `UploadPolicy { small_max_bytes, small_max_parts }`, `upload_file(client, timestamp_ns, file_id, plan)` and `upload_plan_file(..., policy)` upload fresh plans sequentially (saveFilePart vs saveBigFilePart, Bool/response validation, `UploadOutcome` variants `Uploaded/InvalidPlan/MissingRequest/NoResponse/RpcError/Rejected/MalformedBool`). `download_file(client, timestamp_ns, location, total_size, chunk_size = MAX_DOWNLOAD_LIMIT, precise = false, cdn_retry_limit = 3)` (its `Downloaded` outcome carries `mtime: Option<i32>`) iterates `download_ranges`, fulfills main-DC chunks or switches to CDN on redirect, retries `ReuploadNeeded` via `reuploadCdnFile` up to the limit, decrypts via `apply_cdn_chunk`, verifies `file_hashes` and returns `DownloadOutcome` (`Downloaded/InvalidArguments/FileFetchFailed/InvalidFile/InvalidRedirect/ChunkRejected/CdnFetchFailed/CdnInvalid/CdnReuploadFailed/CdnReuploadLimit/CdnChunkRejected/CdnDecryptFailed/CdnNoRedirect/CdnNoHashes/CdnHashInvalid/Incomplete`).
- CDN client and decryption helpers: `decrypt_cdn_chunk(info, offset, data)` and `DownloadAssembler.apply_cdn_chunk(offset, encrypted)` decrypt CDN chunks via AES-CTR at the file offset and store them; `fetch_file_once(client, timestamp_ns, location, offset, limit, precise, cdn_supported)`, `fetch_cdn_file_once(client, timestamp_ns, file_token, offset, limit)` and `reupload_cdn_file_once(client, timestamp_ns, file_token, request_token)` wrap the corresponding RPCs over a blocking `Client`.

## 10. Fake DC test harness

`bloodmt.test` provides a deterministic in-process fake DC for loopback tests:

- `test_auth_key(seed)` returns a deterministic 256-byte auth key.
- `FakeDc.bind(auth_key, session_id, salt)` opens a localhost listener and stores the accepted connection parameters; `accept(seed)` wraps the socket in abridged framing and returns a `FakeDcConn`.
- `FakeDcConn.recv_request()` decrypts one client request into `FakeDcRequest { message_id, seq_no, salt, body }`, updating `requests_received` and `last_client_salt`.
- `send_rpc_result`, `send_rpc_error`, `send_updates`, `send_new_session_created`, `send_pong` and `send_payload` encrypt server payloads with deterministic message ids and sequence numbers; `send_new_session_created` updates the fake DC salt for subsequent packets.
- `close` closes the accepted connection or listener.

Blocking client loops such as `run_difference_loop` are tested by forking the client flow inside `scope` with `std.tasks.PoolTasks` while the main test thread drives the fake DC.

## 11. Additional API request builders

The expanded channels/account/contacts/help closure builders are listed in [section 19](#19-expanded-closure-builders-channelsaccountcontactshelp).

- `bloodmt.messages`: `get_chats(ids)`, `get_full_chat(chat_id)`, `get_common_chats(user_id, max_id, limit)`, `get_unread_mentions(peer, offset_id, add_offset, limit, max_id, min_id, top_msg_id)`, `get_pinned_dialogs(folder_id)`, `get_peer_settings(peer)`, `upload_media(peer, media, business_connection_id)`, `save_draft(peer, message, SaveDraftOptions)`, `get_all_drafts()`, `clear_all_drafts()`, `get_message_edit_data(peer, id)`, `get_scheduled_history(peer, hash)`, `get_scheduled_messages(peer, ids)`, `send_scheduled_messages(peer, ids)`, `delete_scheduled_messages(peer, ids)`, `search_global(query, filter, min_date, max_date, offset_rate, offset_peer, offset_id, limit, SearchGlobalOptions)`, `get_search_counters(peer, filters, saved_peer_id, top_msg_id)`, `get_document_by_hash(sha256, size, mime_type)`, `send_message(peer, message, random_id, SendMessageOptions)`, `send_media(peer, media, message, random_id, SendMediaOptions)`, `forward_messages(from_peer, ids, random_ids, to_peer, ForwardMessagesOptions)` (returns None on empty/mismatched id vectors), `search(peer, query, filter, min_date, max_date, offset_id, add_offset, limit, max_id, min_id, hash, from_id, saved_peer_id, saved_reaction, top_msg_id)`, `get_peer_dialogs(peers)`, `set_typing(peer, action, top_msg_id)`, `edit_message(peer, id, text, EditMessageOptions)` (unified `messages.editMessage`), `delete_messages(ids, revoke)`, `get_history(...)`, `get_dialogs(...)`, `get_messages(ids)` and `read_history(peer, max_id)` return TL payloads ready for `Client.rpc` / `WssClient.rpc`.
- `bloodmt.contacts.get_contacts(hash)` builds `contacts.getContacts` (hash 0 for a full snapshot); `resolve_username(username, referer)` builds `contacts.resolveUsername`; `get_blocked(offset, limit, my_stories_from)`, `search(query, limit, broadcasts, bots)` and `delete_contacts(users)` build blocked-list/search/delete requests.
- `bloodmt.channels.get_channels(channels)`, `join_channel(channel, for_news)`, `leave_channel(channel)`, `create_channel(title, about, CreateChannelOptions)` (note `geo_point` and `address` share schema flag bit 2 and should be supplied together), `invite_to_channel(channel, users)`, `get_participants(channel, filter, offset, limit, hash)` and `edit_title(channel, title)` build the corresponding channel requests.
- `bloodmt.users.get_full_user(id)`, `get_full_user_by_id(user_id, access_hash)` and `get_users(ids)` build `users.getFullUser`/`users.getUsers`.
- `bloodmt.account.update_profile(first_name, last_name, about)`, `update_status(offline)`, `update_username(username)` and `get_password_settings(password)` build `account.updateProfile`/`updateStatus`/`updateUsername`/`getPasswordSettings`.
- Generated response codecs for these calls (`messages.MessagesUnion`, `messages.DialogsUnion`, `messages.Chats`, `contacts.Contacts`, etc.) live in `src/generated/api.blood`.

## 12. End-to-end login flow over a blocking Client

- `bloodmt.auth.request_code(client, timestamp_ns, phone_number, api_id, api_hash)` builds and sends `auth.sendCode`, then classifies `auth.SentCode` via `decode_sent_code`/`classify_sent_code` into `AuthOutcome.CodeSent { info }` (channel App/Sms/Call/FlashCall/MissedCall/EmailCode/SetUpEmailRequired/FragmentSms/FirebaseSms/SmsWord/SmsPhrase, length, pattern, timeout, next_type), `Authorized`, `PaymentRequired`, `SignUpRequired` or typed failure.
- `sign_in_with_code(client, timestamp_ns, phone_number, phone_code_hash, code, password, random_a)` sends `auth.signIn`: returns `Authorized`, `SignUpRequired { phone_code_hash, has_terms_of_service }`, `PasswordNeeded { phone_code_hash }` on `SESSION_PASSWORD_NEEDED` without password, or automatically runs `account.getPassword` + SRP `auth.checkPassword` when `password` and fresh `random_a` are supplied.
- `check_password_login(client, timestamp_ns, password, random_a)` exposes the standalone 2FA SRP step; `login_with_code(...)` chains sendCode + signIn/2FA. Failures are `AuthOutcome.Failed { error: AuthError }` with {NoResponse, Rpc, Malformed, SrpUnavailable} tagged by `AuthStage` (SendCode, SignIn, GetPassword, CheckPassword).
- `bloodmt.crypto.srp_compute_b`, `srp_server_expected_m1` and `srp_server_verify` implement deterministic server-side SRP verifier/proof validation for tests and custom servers.

## 13. Blocking updates runtime

- `run_updates(mut rt, mut client, timestamp_ns, max_steps)` calls `updates.getState` (recording `state` and `unread_count`), then loops `updates.getDifference` applying `DifferenceBatch` slices until `Done`, `TooLong { pts }`, `LimitReached` or typed `Failed { error }`; it returns `UpdatesRunOutcome { status, state, unread_count, batches, events }`. It always reseeds from the server.
- `recover_updates(mut rt, mut client, timestamp_ns, max_steps, save_path)` is the restart path: a seeded persisted state resumes `getDifference` from its pts/qts/date/seq without `getState` (offline updates replay instead of being dropped), an all-zero state is seeded with `getState`, and with `save_path` the runtime is persisted after the seed and every applied batch, including the `TooLong` pts advance. Requires `std.sys.Net` and `std.sys.Fs`.
- Unsafe-RPC reconciliation: `unsafe_rpc_next_step(outcome)` maps an `RpcReconnectOutcome` to `UnsafeRpcNextStep` (`Done`/`RetrySafe`/`RunDifferenceThenDecide`/`FixRequest`); for unknown execution, run `recover_updates` and look for the request's effect before deciding to retry.
- `run_channel_difference(mut runtime, mut client, timestamp_ns, channel_id, channel, filter, limit, max_steps, save_path)` drives `updates.getChannelDifference` using stored per-channel pts (or 0), updates `UpdatesRuntime.channels` after each batch, optionally atomically saves the runtime file via `save_path`, and returns `ChannelRunOutcome` (`Done`/`TooLong`/`LimitReached`/`StalePts { expected, got }`/`Failed`). Stale lower pts responses are rejected without applying events; duplicate pts update timeout metadata without regressing pts. On `channelDifferenceTooLong` the dialog pts and timeout are merged and persisted (latest messages arrive as events), so a restart resumes after the gap instead of re-asking from the stale position. Requires `std.sys.Net` and `std.sys.Fs`.
- `UpdatesRuntime { state, unread_count, channels: Map<i64, ChannelUpdatesState> }` (created with `empty_updates_runtime`/`new_updates_runtime`) exposes `channel_state`, `set_channel_state`, `merge_channel_state` (`Updated`/`Duplicate`/`Stale`/`Invalid`), `save(path)` and `load_updates_runtime(path)` (combined global+channel format, with legacy global-only state file fallback). Standalone `encode_channel_states`/`decode_channel_states`/`save_channel_states_file`/`load_channel_states_file` provide deterministic sorted channel table persistence.
- Socket wiring: `run_socket_updates(mut rt, mut mb, mut client, timestamp_ns, now_ms, config)` (needs `Net`, `Fs` and the `bloodmt.events.Handler` service) services expired MessageBox deadlines and pending difference needs before waiting for a packet, then feeds each socket `Updates` payload through MessageBox sequencing, dispatches typed events (raw TL update when available), fetches account/secret difference and configured channel differences (`ChannelDifferenceTarget { channel_id, channel, filter, limit }`) on demand while queueing interleaved socket updates, acks content-related messages, and syncs/persists state after every packet. `SocketUpdatesConfig { max_packets, max_difference_steps, channel_targets, filter, save_path }` bounds the run; `SocketUpdatesReport` carries status (`PacketLimit`/`Eof`/`Invalid`/`Failed`), packet/payload/malformed/other counters, the aggregated `DispatchReport`, `difference_fetches`, `unresolved_channels` (channels needing difference without a target, left marked for a later run) and `next_deadline_ms`. The explicit `now_ms` clock means a blocking receive cannot wake itself at a deadline: callers re-invoke at `next_deadline_ms` with a fresh clock.
- Pure helpers: `decode_state_snapshot`, `decode_state_unread`, `decode_update_payload`, `process_update_payload`, `classify_update`, `apply_update` (pts/pts_count gap/duplicate detection), `apply_difference_batch`, `apply_channel_difference_batch`, and `ProcessedUpdate` variants for new/edit messages, deletes, read history inbox/outbox, channel inbox/outbox/deletes and difference messages.

## 14. Typed RPC helpers

`bloodmt.TypedRpcError` maps failures uniformly: `NoResponse`, `RpcError { error }`, `MalformedResult` (decode failure/truncation) and `TrailingBytes { at }`. Each method takes a built request body and returns `Result<T, TypedRpcError>` after strict decoding with trailing-byte validation:

- Messages: `rpc_messages_send_message`, `rpc_messages_send_media`, `rpc_messages_forward_messages`, `rpc_messages_edit_message` (`UpdatesUnion`), `rpc_messages_delete_messages`/`rpc_messages_read_history` (`MessagesAffectedMessages`), `rpc_messages_get_history`/`rpc_messages_get_messages`/`rpc_messages_search` (`MessagesMessagesUnion`), `rpc_messages_get_dialogs` (`MessagesDialogsUnion`), `rpc_messages_get_peer_dialogs` (`MessagesPeerDialogs`).
- Channels: `rpc_channels_create_channel`/`rpc_channels_leave_channel` (`UpdatesUnion`), `rpc_channels_invite_to_channel` (`MessagesInvitedUsers`), `rpc_channels_get_participants` (`ChannelsChannelParticipantsUnion`), `rpc_channels_join_channel` (`MessagesChatInviteJoinResultUnion`).
- Contacts: `rpc_contacts_get_contacts` (`ContactsContactsUnion`), `rpc_contacts_resolve_username` (`ContactsResolvedPeer`).
- Users: `rpc_users_get_full_user` (`UsersUserFull`), `rpc_users_get_users` (`Vec<UserUnion>`).
- Account: `rpc_account_get_password` (`AccountPassword`), `rpc_account_update_profile` (`UserUnion`), `rpc_account_update_status` (`bool`), `rpc_account_update_username` (`UserUnion`), `rpc_account_get_password_settings` (`AccountPasswordSettings`).
- Upload/CDN hashes: `upload.get_file_hashes(location, offset)` and `upload.get_cdn_file_hashes(file_token, offset)` return request bodies; typed RPC helpers `rpc_upload_get_file_hashes`/`rpc_upload_get_cdn_file_hashes` decode `Vector<FileHash>` strictly.
- Additional expanded-closure helpers: `rpc_messages_upload_media` (`MessageMediaUnion`), `rpc_messages_save_draft`/`rpc_messages_clear_all_drafts` (`bool`), `rpc_messages_get_all_drafts`/`rpc_messages_send_scheduled_messages`/`rpc_messages_delete_scheduled_messages` (`UpdatesUnion`), `rpc_messages_get_message_edit_data` (`MessagesMessageEditData`), `rpc_messages_get_scheduled_history`/`rpc_messages_get_scheduled_messages`/`rpc_messages_search_global` (`MessagesMessagesUnion`), `rpc_messages_get_search_counters` (`Vec<MessagesSearchCounter>`), `rpc_messages_get_document_by_hash` (`DocumentUnion`); `rpc_messages_get_chats`/`rpc_messages_get_common_chats` (`MessagesChatsUnion`), `rpc_messages_get_full_chat` (`MessagesChatFull`), `rpc_messages_get_unread_mentions` (`MessagesMessagesUnion`), `rpc_messages_get_pinned_dialogs` (`MessagesPeerDialogs`), `rpc_messages_get_peer_settings` (`MessagesPeerSettings`), `rpc_channels_edit_title` (`UpdatesUnion`), `rpc_contacts_get_blocked` (`ContactsBlockedUnion`), `rpc_contacts_search` (`ContactsFound`), `rpc_contacts_delete_contacts` (`UpdatesUnion`).

Strict public decoders (`decode_rpc_updates`, `decode_rpc_messages_messages`, `decode_rpc_bool`, etc.) are available for offline tests or custom transports. On `ObfuscatedClient` and `WssClient` (and `Client` itself) the same decoders plug into `rpc_typed(timestamp_ns, body, decode)`, e.g. `client.rpc_typed(ts, body, bloodmt.decode_rpc_updates)` returns `Result<UpdatesUnion, TypedRpcError>` with identical NoResponse/RpcError/MalformedResult/TrailingBytes mapping via `typed_rpc_outcome`; named `rpc_*` helpers above are `Client` conveniences over the same core.

## 15. High-level blocking client ergonomics

- `HistoryPaginator.new(peer, limit, max_id, min_id)` and `DialogPaginator.new(limit, exclude_pinned, folder_id)` return option cursors; `paginator.next_page(mut client, timestamp_ns)` returns `Result<HistoryPage/DialogPage, TypedRpcError>` and advances `offset_id`/`offset_date`/`offset_peer`/fetched counters. Once `done`, further calls return an empty done page without network I/O. RPC/decode failures propagate as errors without advancing the cursor. Both are blocking and single-threaded per client.
- Friendly iterators: `client.get_messages(peer, page_limit, limit, max_id, min_id)` returns a `MessageIter` and `client.iter_dialogs(page_limit, limit, exclude_pinned, folder_id)` a `DialogIter` (also constructible directly via `MessageIter.new`/`DialogIter.new`). `iter.next(mut client, timestamp_ns)` yields one buffered item at a time, fetching a page only when the buffer drains; `iter.collect(mut client, timestamp_ns)` drains into `TotalMessages`/`TotalDialogs` with the last server `total` and side chats/users. An optional total `limit` caps yielded items and shrinks the final page request. A failed fetch leaves buffer and cursor unchanged, so retrying `next` is safe.
- Friendly wrappers: `send_message` (alias of `send_text_message`), `forward_messages` (returns `None` without RPC when the builder rejects empty/mismatched ids), `read_history`, `set_typing` (Bool result) and `fetch_messages_by_id`.
- Client action helpers: `send_text_message`, `send_media_message`, `edit_message_text`, `delete_messages_by_id`, `resolve_username_info`, `fetch_contacts`, `join_channel_action`, `leave_channel_action`, `fetch_channel_participants` build requests and call the typed RPC helpers, returning `Result<GeneratedType, TypedRpcError>`.
- `examples/demo_flow.blood` builds and runs offline: it starts a deterministic FakeDc server, resolves `durov`, sends a message and paginates two history pages, printing `demo ok resolved_user=42 pages=2 messages=3`.

## 16. Optional concurrent multi-part upload

`bloodmt.parallel_upload_file(specs, data, part_size, file_id, timestamp_ns, policy, retries = 0)` uploads parts concurrently on `std.tasks`:

- **Capabilities/thread safety**: needs `std.tasks.Tasks` and `std.sys.Net`. The caller provides one `RpcWorkerSpec { addr, port, auth_key, session_id, salt, time_offset_seconds }` per worker; specs must be non-empty, have a non-zero port/auth key and unique `session_id` values. Each worker opens and owns a separate `Client` connection/session; a `Client` is never shared across workers. Concurrency is bounded by the number of worker specs (and part count); workers are spawned via `std.tasks.run_workers` and joined before returning.
- **Validation/plan**: uses `upload.new_upload_plan`/`upload_plan_valid`; `UploadPolicy` decides `saveFilePart` vs `saveBigFilePart`. Parts are assigned round-robin to workers. With `retries > 0`, a part lost to transport failure (`NoResponse`) is re-sent up to that many times on a fresh connection (re-sending a file part is idempotent); `Rpc`/`Rejected`/`MalformedBool` answers are final and never retried. Read-only input bytes are shared; no mutable RPC state is shared.
- **Deterministic outcome**: returns `ParallelUploadOutcome`: `Uploaded { file_id, parts, total_bytes, big, concurrency }`, `InvalidPlan`, `InvalidWorkers`, or `Failed { worker, part, reason }` (reasons: `ConnectFailed`, `NoResponse`, `Rpc { error }`, `Rejected`, `MalformedBool`, `InvalidRequest`, `Incomplete`). When multiple workers fail, the failure with the lowest part index wins (ties by sorted worker report), independent of scheduling. Partial uploads on failure remain retryable by the caller with the same file id/part plan.
- Workers block the calling function until all assigned parts finish or fail; concurrent execution requires a thread pool (`PoolTasks`); the single-threaded/inline task layer runs workers sequentially with identical results.

## 17. Optional concurrent multi-range download

`bloodmt.parallel_download_file(specs, location, total_size, chunk_size, timestamp_ns, options)` downloads ranges concurrently on `std.tasks`:

- **Workers/concurrency**: same `RpcWorkerSpec` rules as parallel upload (unique session ids, one owned `Client` per worker). Ranges are assigned round-robin; effective concurrency is `parallel_download_concurrency(workers, ranges, Tasks.width())`, bounded by PoolTasks width - 1 because slot 0 belongs to the calling thread parked as supervisor.
- **CDN**: `cdn_supported` is always requested. A worker receiving `upload.fileCdnRedirect` switches its remaining ranges to `upload.getCdnFile` on its own connection, retries `ReuploadNeeded` via `upload.reuploadCdnFile` up to `options.cdn_retry_limit`, decrypts AES-256-CTR chunks, and the assembled plaintext is verified against the redirect `file_hashes` (SHA-256) before success; mismatch returns `.CdnHashInvalid`, missing hashes `.CdnNoHashes`. Note: like sequential `download_file`, CDN ranges are fetched over the worker's existing connection rather than a dedicated CDN-DC session.
- **File-reference expiry**: on `FILE_REFERENCE_EXPIRED` (see `bloodmt.mtproto.is_file_reference_expired`) a worker switches once to `options.refreshed_location` — a location re-read from the source message/document by the caller, or built with `bloodmt.upload.with_file_reference(location, fresh_reference)` — and retries its current range; `Downloaded.refreshes` counts recovered workers. Without a refreshed location the outcome is `Failed { reason: .FileReferenceExpired }`.
- **Deterministic outcome**: `ParallelDownloadOutcome` is `Downloaded { bytes, mtime, from_cdn, concurrency, refreshes }`, `InvalidWorkers`, `InvalidArguments`, `Failed { worker, offset, reason }` (lowest offset wins), `CdnHashInvalid`, `CdnNoHashes` or `Incomplete { received, expected }`.

## 18. Opt-in live test-DC probe

`bloodmt.live` provides an explicitly opt-in diagnostic harness for Telegram test DCs:

- Disabled-by-default behavior is enforced by `parse_live_config(enabled, addr, port, key_n, key_e)`: only `enabled == Option.Some("1")` enables the probe; any other value (including missing or `"0"`) returns `.Disabled` without network activity.
- When enabled, required env settings are: `BLOODMT_LIVE_DC_ADDR` (dotted IPv4), `BLOODMT_LIVE_SERVER_KEY_N` and `BLOODMT_LIVE_SERVER_KEY_E` (hex RSA server keys). Optional: `BLOODMT_LIVE_DC_PORT` (default `443`) and `BLOODMT_LIVE_TIMESTAMP_NS` (override the probe timestamp; otherwise `std.sys.Clock.now()`). Missing/invalid fields return `.Missing { field }` or `.Invalid { field }` and the example prints a clear diagnostic.
- `probe_live_test_dc(config, timestamp_ns)` runs the plain `req_pq_multi` auth-key handshake over abridged TCP, opens an encrypted `Client` session, sends `help.getConfig` (retrying once on `BadServerSalt` after the session salt update), and returns `LiveProbeResult.Ok { test_mode, this_dc, dc_options }` or a structured failure (`HandshakeFailed`, `TransportFailed`, `RpcError`, `NoResponse`, `MalformedResponse`). It is an *unauthenticated* probe (no login, no production credentials); handshake nonces are derived deterministically from the timestamp, so never reuse the resulting auth key for a real account.
- `examples/live_test_dc.blood` builds and runs offline in the default state, printing `live test-DC probe disabled (...)` and exiting successfully without opening sockets.

## 19. Expanded closure builders (channels/account/contacts/help)

- Channels: `get_full_channel(channel)`, `delete_channel(channel)`, `edit_photo(channel, photo)`, `edit_admin(channel, user_id, admin_rights, rank)`, `edit_banned(channel, participant, banned_rights)`, `AdminLogOptions`+`get_admin_log(channel, query, max_id, min_id, limit, options)`, `set_discussion_group(broadcast, group)`, `AdminedPublicChannelsOptions`+`get_admined_public_channels(options)`.
- Account: `get_authorizations()`, `reset_authorization(hash)`, `get_web_authorizations()`, `reset_web_authorization(hash)`, `get_notify_settings(peer)`, `update_notify_settings(peer, settings)`.
- Contacts: `get_statuses()`, `block(peer, my_stories_from)`, `unblock(peer, my_stories_from)`.
- Help: `bloodmt.help.get_app_config(hash)`.
- Typed RPC/decoders: `rpc_channels_get_full_channel` (`MessagesChatFull`), `rpc_channels_delete_channel`/`rpc_channels_edit_photo`/`rpc_channels_edit_admin`/`rpc_channels_edit_banned` (`UpdatesUnion`), `rpc_channels_get_admin_log` (`ChannelsAdminLogResults`), `rpc_channels_set_discussion_group` (`bool`), `rpc_channels_get_admined_public_channels` (`MessagesChatsUnion`), `rpc_account_get_authorizations` (`AccountAuthorizations`), `rpc_account_reset_authorization` (`bool`), `rpc_account_get_web_authorizations` (`AccountWebAuthorizations`), `rpc_account_reset_web_authorization` (`bool`), `rpc_account_get_notify_settings` (`PeerNotifySettings`), `rpc_account_update_notify_settings` (`bool`), `rpc_contacts_get_statuses` (`Vec<ContactStatus>`), `rpc_contacts_block`/`rpc_contacts_unblock` (`bool`), `rpc_help_get_app_config` (`HelpAppConfigUnion`). Closure at that expansion was 1,291 structs / 150 unions/enums (see section 20 for the current count).
>>>>>>> 576cd87 (docs: final CHANGELOG/PLAN sync, collapse merge duplicates)
- Typed RPC/decoders: `rpc_channels_get_full_channel` (`MessagesChatFull`), `rpc_channels_delete_channel`/`rpc_channels_edit_photo`/`rpc_channels_edit_admin`/`rpc_channels_edit_banned` (`UpdatesUnion`), `rpc_channels_get_admin_log` (`ChannelsAdminLogResults`), `rpc_channels_set_discussion_group` (`bool`), `rpc_channels_get_admined_public_channels` (`MessagesChatsUnion`), `rpc_account_get_authorizations` (`AccountAuthorizations`), `rpc_account_reset_authorization` (`bool`), `rpc_account_get_web_authorizations` (`AccountWebAuthorizations`), `rpc_account_reset_web_authorization` (`bool`), `rpc_account_get_notify_settings` (`PeerNotifySettings`), `rpc_account_update_notify_settings` (`bool`), `rpc_contacts_get_statuses` (`Vec<ContactStatus>`), `rpc_contacts_block`/`rpc_contacts_unblock` (`bool`), `rpc_help_get_app_config` (`HelpAppConfigUnion`). Closure after that batch: 1,291 structs / 150 unions/enums (1,329 / 152 after expansion #7, section 21).

## 20. Entity cache and peer addressing

`bloodmt.peer` caches users/chats/channels with their access hashes so callers address peers by id or username instead of threading hashes by hand:

- `PeerId` (`PeerId.user/chat/channel(id)`) packs to Bot API dialog ids (`packed()`/`PeerId.from_packed`) and converts to/from TL `Peer` (`from_peer`/`to_peer`). `PeerRef { id, access_hash }` (hash 0 = ambient) converts to `InputPeer`/`InputUser`/`InputChannel`. `PeerInfo` is the cached record (username(s), title, bot/self/broadcast/megagroup flags).
- `EntityCache.new(limit = 5000)` (random HashDoS key; `EntityCache.with_key(key, limit)` for deterministic embedding) is a bounded LRU cache. Both indexes (packed id, username) are `std.SecureMap`, since keys come from server payloads. Eviction is least-recently-used first, but the self entity and pinned peers (`pin`/`set_pinned_channels`, for channels with persisted update state) are never evicted.
- Fill it through one funnel: `cache.extend(users, chats)`, `extend_from_updates(updates)`, or `extend_from_resolved(resolved)` (returns the resolved `PeerRef`). Empty and `min` constructors are skipped — a min access hash is only valid in its original context. A zero hash never overwrites a known hash; username renames move the index entry.
- Look up with `cache.input_peer(id)`, `cache.input_peer_by_username("@name")` (case/`@` normalized; self maps to `InputPeerSelf`), `cache.peer_ref(id)` / `peer_ref_by_username(name)`, `cache.self_ref()`.
- Username resolution: `bloodmt.peer.resolve_username_cached(mut client, timestamp_ns, mut cache, name)` answers from cache without an RPC on a hit and otherwise calls `contacts.resolveUsername` and caches the result; `resolve_username_fresh` always goes to the network for freshness.
- Persistence: `encode_entity_cache`/`decode_entity_cache` (deterministic, strict) with atomic `save_entity_cache_file`/`load_entity_cache_file`, in the same magic/version binary style as session state. `encode_session_bundle(session, cache)`/`decode_session_bundle_with_key(key, data)` embed the unchanged session-state bytes plus the cache in one file, so channel difference after a restart can take the access hash from the restored cache.
## 21. Expanded closure builders #7 (message interaction, channels, help)

- Help: `bloodmt.help.get_app_config(hash)`, `get_nearest_dc()`, `get_config()`, `get_cdn_config()`, `get_support()`, `get_terms_of_service_update()`, `get_app_update(source)`.
- Message interaction: `bloodmt.messages.send_multi_media(peer, multi_media, options)`, `send_reaction(peer, msg_id, reaction, big, add_to_recent)`, `get_messages_views`, `get_message_reactions_list`, `read_message_contents`, `read_mentions`, `get_replies`, `get_discussion_message`, `update_pinned_message`, `unpin_all_messages`, `delete_history(peer, max_id, options)`.
- Channel reading/admin: `bloodmt.channels.get_messages`, `read_history`, `get_participant`, `check_username`, `update_username`, `export_message_link`, `delete_history`, `toggle_slow_mode`.
- Typed RPC/decoders: `rpc_channels_get_full_channel` (`MessagesChatFull`), `rpc_channels_delete_channel`/`rpc_channels_edit_photo`/`rpc_channels_edit_admin`/`rpc_channels_edit_banned` (`UpdatesUnion`), `rpc_channels_get_admin_log` (`ChannelsAdminLogResults`), `rpc_channels_set_discussion_group` (`bool`), `rpc_channels_get_admined_public_channels` (`MessagesChatsUnion`), `rpc_account_get_authorizations` (`AccountAuthorizations`), `rpc_account_reset_authorization` (`bool`), `rpc_account_get_web_authorizations` (`AccountWebAuthorizations`), `rpc_account_reset_web_authorization` (`bool`), `rpc_account_get_notify_settings` (`PeerNotifySettings`), `rpc_account_update_notify_settings` (`bool`), `rpc_contacts_get_statuses` (`Vec<ContactStatus>`), `rpc_contacts_block`/`rpc_contacts_unblock` (`bool`), `rpc_help_get_app_config` (`HelpAppConfigUnion`). Closure is now 1,329 structs / 152 unions/enums.

## 21. Concurrent pooled invoke
## 22. Concurrent pooled invoke
- Basic chats/invites: `bloodmt.messages.create_chat(users, title, ttl_period)`, `edit_chat_title`, `edit_chat_photo`, `add_chat_user`, `delete_chat_user`, `export_chat_invite(peer, options)`, `check_chat_invite(hash)`, `import_chat_invite(hash)`, `migrate_chat(chat_id)`, `start_bot(bot, peer, random_id, start_param)`, `get_web_page_preview(message, entities)`.
- Contacts: `bloodmt.contacts.import_contacts`, `add_contact`, `accept_contact`, `delete_by_phones`, `get_saved`, `resolve_phone`.
- Photos: `bloodmt.photos.update_profile_photo`, `upload_profile_photo(options)`, `delete_photos`, `get_user_photos`, `upload_contact_profile_photo(user_id, options)`.
- Help info: `bloodmt.help.get_invite_text`, `get_recent_me_urls`, `accept_terms_of_service`, `get_deep_link_info`, `get_support_name`, `get_countries_list`, `get_timezones_list`.
- Typed RPC/decoders for expansion #8 follow the same `Client.rpc_<method>` / `decode_rpc_<result>` naming, including vector results (`decode_rpc_saved_contacts`, `decode_rpc_long_vector`). Closure is now 1,391 structs / 159 unions/enums.
## 18. Concurrent pooled invoke

`bloodmt.invoke_channel(config)` returns an `InvokeHandle` plus the actor's request channel. Fork `bloodmt.run_invoke_actor(move client, rx, config)` inside a `scope` (connect the client inside the fork — a linear client cannot be captured by `fork`; `rx` is borrowed by the actor and consumed by the owner with `close_drain` after joining it) (needs `std.tasks.Tasks` + `std.sys.Net` + `std.sys.Clock`, e.g. `PoolTasks`/`Clock.Live` at the root), share the handle with `handle.share()`, and `handle.submit(timestamp_ns, move body)` from any task: it returns a linear `ReplyHandle` whose `wait()` yields exactly one `InvokeOutcome` (`Result`, `RpcError`, `Disconnected`, `NoResponse`, `InvalidRequest`), or a `SubmitError` with the body back when the bounded queue is full or closed. Queued requests are packed into one `msg_container` per batch and correlated by `req_msg_id`, so replies may arrive out of order. Close every handle to stop the actor; it returns an `InvokeActorReport` with batch/request/resolved/disconnected/resent/ping/pong/reconnect counters. `handle.wait_typed(decode)` (or `outcome.into_typed(decode)`) decodes the answer with any `decode_rpc_*` decoder, returning `ActorTypedError` (`Typed(TypedRpcError)`, `Disconnected`, `InvalidRequest`). Set `InvokeConfig.keepalive_interval_ms` to race the idle queue wait against an MTProto ping deadline (pong correlated during the next batch read), and `reconnect_addr` + `reconnect_policy` to reconnect in-actor after a transport drop: pending replies resolve `Disconnected` and are never replayed, the next batch runs on the new connection.

`bloodmt.invoke_pooled(specs, bodies, timestamp_ns, config)` is the one-shot form: bodies go round-robin over independent `RpcWorkerSpec` connections (at most `pool_width(width, specs.len())` workers, keeping one task slot for the waiting caller) and outcomes return in submission order.
<<<<<<< HEAD

## 22. Typed event dispatch
=======
## 23. Typed event dispatch

`bloodmt.events` turns decoded TL updates into typed `Event` values and delivers them to a handler service — no capturing closures: handler state lives in a named struct owned by the layer you provide.

- `build_event(update)` / `build_events(updates)` classify `UpdateUnion` into `NewMessage`, `EditMessage`, `DeleteMessages`, `CallbackQuery` (bot and inline, `inline` flag), `InlineQuery`, `InlineSend`; anything else is preserved as `Event.Raw { update }` instead of being dropped. Message events carry peer/sender as `EventPeer`, outgoing flag, date, text and pts when the update has them.
- `event_from_processed(processed)` maps updates-runtime `ProcessedUpdate` batches to events where payload allows (read-history and `Other` return `None`).
- Filters are plain data: `new_filter()` matches everything; set `kinds`, `peers`, `users`, `outgoing`, `text_contains`, `command` (e.g. `/start`, word-boundary aware) or `callback_data_prefix` to narrow. Combine with `filter_matches_all` / `filter_matches_any`.
- Implement `bloodmt.events.Handler` with a layer (`fn on_event(event) -> Dispatch fails { HandlerError }`), then `provide { YourLayer(state) } { dispatch_events(events, filter) }`. `Dispatch.Stop` halts the rest of the batch; a handler failure is counted in `DispatchReport.errors` and delivery continues. `bloodmt.events.Ignore` drops everything; `Recorder` (`open_recorder`/`close_recorder`) records delivered kinds for tests.
