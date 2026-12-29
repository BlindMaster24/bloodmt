# Examples

| Example | Build | Description |
|---|---|---|
| `hello` | `blood build bloodmt.examples.hello.main -o hello` | Prints `hello from bloodmt (MTProto layer 238)` and tests the pinned layer. |
| `demo_flow` | `blood build bloodmt.examples.demo_flow.main -o demo_flow` | Runs an offline end-to-end FakeDc flow: resolve username, send message, paginate history. |
| `live_test_dc` | `blood build bloodmt.examples.live_test_dc.main -o live_test_dc` | Opt-in live test-DC probe. Without `BLOODMT_LIVE_TEST_DC=1` plus endpoint/RSA-key env vars it prints a disabled notice and never touches the network. |
| `live_multi_dc` | `blood build bloodmt.examples.live_multi_dc.main -o live_multi_dc` | Opt-in multi-DC live suite. Without `BLOODMT_LIVE_MULTI_DC=1` plus `BLOODMT_LIVE_DCS` (e.g. `1,2,3` test-DC ids or `id:ipv4[:port]` entries) and RSA-key env vars it prints a disabled notice and never touches the network. With them, it probes each DC unauthenticated (handshake + `help.getConfig`), prints per-DC results plus `live suite: ok/total ok`, and exits 0 only when every DC passes (1 on probe failure, 2 on misconfiguration). |
| `session_string` | `blood build bloodmt.examples.session_string.main -o session_string` | Offline session persistence: `bloodmt1:` and Telethon string export/import roundtrip plus the in-memory store (fake key, no network). |
| `peer_cache` | `blood build bloodmt.examples.peer_cache.main -o peer_cache` | Offline entity cache: remember peers, resolve a username to an `InputPeer`, packed peer-id roundtrip. |
| `perf_smoke` | `blood build bloodmt.examples.perf_smoke.main -o perf_smoke` | Perf smoke for the TL codec and MTProto containers: ns/op plus `std.perf` heap-alloc/buffer-copy deltas for 64 KiB TL bytes, scalar encode, 64x1 KiB container and 64 KiB rpc_result roundtrips. Machine/load dependent; compare interleaved runs, not absolute numbers. |
| `qr_login` | `blood build bloodmt.examples.qr_login.main -o qr_login` | Offline QR login state-machine walk to the waiting-for-scan state. |
| `events` | `blood build bloodmt.examples.events.main -o events` | Offline typed-event dispatch with a kind filter and recording handler. |
| `download` | `blood build bloodmt.examples.download.main -o download` | Offline parallel-download range planning and PoolTasks width-1 concurrency cap. |
