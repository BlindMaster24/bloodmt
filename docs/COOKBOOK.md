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
let sent = bloodmt.mtproto.next_request(session, timestamp_ns, body) ?? return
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
let decrypted = bloodmt.crypto.decrypt_payload(auth_key, encrypted.msg_key, encrypted.data, true) ?? return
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
let config = bloodmt.auth.HandshakeConfig { /* api_id, api_hash, dc_id, ... */ }
let (client, first) = bloodmt.auth.handshake_start(config)
```

Feed each decoded server response to `bloodmt.auth.handshake_step(client, response)` until the outcome yields `HandshakeResult` with the derived auth key. `perform_handshake(transport, config)` runs the loop over a live `TcpTransport`.

## Advance updates state

```blood
let st = bloodmt.updates.new_updates_state()
match bloodmt.updates.check_pts(st, pts, pts_count) {
    .Ok => bloodmt.updates.advance_pts(mut st, pts),
    .Duplicate => {},
    .Gap => { /* fetch difference via get_difference */ }
}
```

Request difference updates with `bloodmt.updates.get_difference(st.pts, st.date, st.qts)`.

## Test a fake server over loopback

See `tests/client_rpc_tests.blood` and `tests/obfuscated_transport_tests.blood` for complete patterns:

- Create a listener with `std.sys.Net.listen(std.sys.SocketAddr.localhost(0u16), ...)`.
- Connect a client to `0x7f000001u32` and the listener port.
- Accept on the server side, decode with `bloodmt.mtproto.decode_encrypted`, and send replies built with `bloodmt.mtproto.encode_server_packet`.
- Wrap the test in `provide { std.sys.Net.Live }`.

## Handle RPC flood waits

```blood
let err = bloodmt.mtproto.RpcCallError { code: 420, message: "FLOOD_WAIT_30" }
assert bloodmt.mtproto.is_flood_wait(err)
assert bloodmt.mtproto.flood_wait_seconds(err) is .Some(30i64)
```

Sleep for the returned duration before retrying; do not retry immediately.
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
let ranges = bloodmt.upload.download_ranges(total_size) ?? return
for r in 0..ranges.len() {
    let body = bloodmt.upload.get_file(location, ranges[r].offset, ranges[r].limit) ?? return
    // send through Client.rpc; decode with decode_upload_file and append FetchedFile.Data.bytes
}
```

## Channel differences

```blood
let channel = bloodmt.tl.InputChannelUnion.InputChannel(bloodmt.tl.InputChannel { channel_id: 111i64, access_hash: 222i64 })
let filter = bloodmt.tl.ChannelMessagesFilterUnion.ChannelMessagesFilterEmpty(bloodmt.tl.ChannelMessagesFilterEmpty {})
let body = bloodmt.updates.get_channel_difference(channel, filter, pts, 100i32) ?? return
// send body through Client.rpc, then:
let step = bloodmt.updates.apply_channel_difference(payload)
```

`ChannelDifferenceStep.Difference { final, pts, timeout, new_messages, other_updates, chats, users }` carries counts and state; `TooLong` asks you to refresh dialogs/messages; `Empty` only updates pts/timeout.
