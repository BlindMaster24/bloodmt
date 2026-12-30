# Testing bloodmt

All tests are deterministic and offline. Current `main` suite: **360 tests** — 350 in `tests/`, 8 generator tests in `tools/`, 1 inline in `src/`, 1 in `examples/` (`hello`). The suite covers vectors, protocol state machines, loopback sockets and temporary-file persistence.

## Running the suite

```sh
blood check
blood test
blood test tests/session_tests.blood
blood lint
```

`blood test` discovers tests in `tests/` and inline `test "..."` blocks. Each test is a sentence and asserts concrete facts.

## Test categories

- **Crypto vectors**: AES-256 ECB/IGE/CTR vectors, counter-carry and offset-addressed `ctr_crypt_at` checks, MTProto 2.0 KDF/encrypt/decrypt roundtrips, RSA PKCS#1 v1.5/fingerprint, BigInt math/factorization, constant-time equality.
- **TL codecs**: generated encode/decode roundtrips for constructors and vectors, auth/updates/upload/messages/contacts/channels/users/account/upload request builders (including chats/full chat/common chats/mentions/pinned/peer settings, channel title editing, blocked/search/delete contacts, username/password-settings helpers) (including media/forward/search/typing/channel management/profile encoding), malformed/truncated input failures.
- **Transports**: abridged/intermediate/full framing, CRC corruption, partial byte-wise streams, oversized frames, `TcpTransport` loopback, obfuscated2 header and stream roundtrips.
- **Auth**: handshake state machine with simulated server responses, DH validation/derivation helpers, nonce hashes, auth request builders, SRP-6a password proof, login-token and password-recovery builders/decoders.
- **Session**: message ids/seq numbers, padding, request encryption, server packet decoding, RPC result/error, containers, acks, bad salt/message notifications, future salts, ping/pong, `new_session_created`, persistence.
- **Updates/pool**: state transitions/checks, binary and file persistence, DC option tables, `ReconnectPolicy` delay schedules, `Client.reconnect` session preservation, failed reconnect transport retention and `DcPool` multi-DC connects/reconnects over FakeDc.
- **High-level clients**: `Client.rpc`, `ObfuscatedClient` and `WssClient.rpc` over loopback listeners.
- **WSS**: `WssTransport`/`WssClient` loopback `ws://` tests with a deterministic raw-socket RFC 6455 server, fail-closed insecure/private-address checks, invalid payload/text-frame rejection and a `wss://` TLS ClientHello probe.
- **Uploads/downloads**: part splitting and plans, builder validation, `upload.File` decoding, `DownloadAssembler` chunk ordering/bounds/overlap/completion, CDN redirect metadata, `getCdnFile`/`reuploadCdnFile` builders, `upload.CdnFile` and `Vector<FileHash>` decoders, CDN chunk decryption/assembly, SHA-256 `file_hashes` verification and `check_cdn_hashes` states, `fetch_file_once`/`fetch_cdn_file_once`/`reupload_cdn_file_once` over FakeDc, and FakeDc upload/download request flows.
- **Reconnect-aware RPC**: FakeDc tests for idempotent retry after a dropped response, non-idempotent response loss without resend (follow-up request verified), response-before-disconnect, policy exhaustion, `connect_with_policy` failure, and pooled endpoint switching.
- **Auth/updates audit**: fixed-seed `tests/orchestration_v2_audit_tests.blood` covering SRP server verification/tampering, random/truncated auth decoder fuzz, random pts progression/duplicate/gap invariants, fuzzed update/difference/channel-difference/state decoders, strict trailing-byte rejection and invalid Bool rejection.
- **Orchestration/reconnect audit**: fixed-seed `tests/orchestration_audit_tests.blood` covering `UploadPolicy` threshold boundaries and plan validation, random `download_ranges` coverage/alignment, random `ReconnectPolicy` monotonic capped delays, f64 special-bit roundtrips, generated vector-count guards and random decoder fuzz inputs, and random SHA-256 `file_hashes` range verification/mutation rejection.
- **Media transfer orchestration**: FakeDc end-to-end multi-part small and big uploads, malformed/false/RPC-error upload outcomes, multi-range non-CDN downloads, CDN redirect with reupload retry and updated hash verification, CDN invalid/hash-invalid responses and reupload retry-limit exhaustion.
- **High-level helpers/example**: FakeDc history and dialog pagination (cursor advance, done/no extra RPC, count stop), high-level action helper sequence across namespaces, and error propagation without cursor movement. `examples/demo_flow.blood` has no inline test block; verify it by building and running it manually (expected output `demo ok resolved_user=42 pages=2 messages=3`).
- **Live probe safety**: `tests/live_probe_tests.blood` verifies disabled-by-default parsing, field validation, hex/IPv4 parsing, multi-DC suite target-list parsing (test-DC ids, explicit endpoints, duplicates/limits), and offline suite summary/report formatting. `examples/live_test_dc.blood` and `examples/live_multi_dc.blood` have no inline test blocks; building and running them without env vars manually asserts the default offline disabled notices. The live suite itself is opt-in only (`BLOODMT_LIVE_MULTI_DC=1`) and never runs in CI.
- **Frontier audit/fuzz**: `tests/frontier_audit_tests.blood` covers strict new-closure decoders (all truncation prefixes, trailing bytes, deterministic noise corpus), malformed pagination responses leaving the cursor reusable, deterministic lowest-failing-part tie-break for parallel upload, and generated live-config parser roundtrips/rejections.
- **Concurrency**: `tests/concurrent_tests.blood` runs parallel uploads over multiple FakeDc listeners/session ids and verifies part routing, `saveBigFilePart` policy selection, invalid worker/plan rejection, connection failure, and server rejection mapping.
- **Expanded closure 4**: `tests/api_expanded4_tests.blood` verifies channel/account/contacts/help builders and flags, strict typed decoders (including `Vector<ContactStatus>`), and FakeDc typed RPC decoding.
- **Typed RPC**: FakeDc positive result decoding across messages/channels/contacts/users/account namespaces, RPC error/malformed/trailing-bytes/vector-guard/no-response mapping and strict decoder unit checks.
- **Channel state persistence**: deterministic channel table encode/decode/strict rejection, runtime combined + legacy file loading, malformed/corrupt state files, multi-batch FakeDc channel flow saving after each batch and resuming after restart, duplicate/stale pts merge and FakeDc stale/duplicate responses.
- **Updates runtime**: FakeDc sequential difference batches (Slice+Finished) with event decoding and file persistence roundtrip, empty differences, pts gap/duplicate detection, malformed difference payloads and RPC errors, and channel difference multi-batch loop with channel update events.
- **Auth flow orchestration**: SentCode classification (App/Fragment/Email/payment/success/malformed), FakeDc happy-path login, 2FA SRP flow with deterministic server verifier/proof validation, PasswordNeeded, SignUpRequired, RPC errors and malformed/truncated sendCode/signIn responses.
- **Fake DC flows**: `bloodmt.test.FakeDc` loopback tests for encrypted RPC results/errors, `new_session_created`, pong, `run_difference_loop` (Slice/Finished/TooLong/error/LimitReached), `fetch_channel_difference_once` and media upload requests.
- **Entity/session/invoke/events**: entity-cache LRU/pin/persistence and username resolution, session-store envelope corruption (every-byte-flip/truncation) and string/Telethon interop, invoke-actor batching/correlation/queue-full/disconnect/bad_msg resend, MessageBox gap/deadline/own-update sequencing, typed event filters and handler dispatch.
- **Proxy/MTProxy/IPv6**: endpoint parsing/validation, SOCKS5/HTTP CONNECT handshake codecs and loopback tunneling, MTProxy secret parsing and plain/`dd` framing (`ee` fails closed).
- **RPC error policy**: flood/slowmode wait parsing, DC migration kinds, retry decision thresholds/caps/budgets.

## Capabilities and fixtures

- **Loopback networking**: wrap in `provide { std.sys.Net.Live }`. Bind a listener on `std.sys.SocketAddr.localhost(0u16)`, accept a socket, and connect the client to `0x7f000001u32` + port. Close listeners with `defer std.sys.Net.close_quiet(move listener)`.
- **Filesystem tests**: wrap in `provide { std.sys.SystemFs, std.sys.SystemEnv }`, create `std.r#test.TempDir.with_prefix("bloodmt_")?`, and `defer std.r#test.TempDir.close_quiet(move dir)`.
- **Deterministic auth keys**: build 256-byte keys by pushing `i.to_u8()` for `i in 0..256u64`; never use real credentials.
- **Deterministic fuzz helpers**: `tests/audit_fuzz_tests.blood` defines a fixed-seed `AuditRng` (xorshift64* shipping with wrapping u64 ops), TL truncation/malformed-input matrices, byte-by-byte framing sweeps, AES-CTR carry/offset vectors, persistence corruption cases and DownloadAssembler interval-model checks.
- **Fake server packets**: `encode_server_packet(auth_key, salt, session_id, message_id, seq_no, payload, padding_seed)` creates encrypted server envelopes that `Session.receive_packet` can decode; prefer `bloodmt.test.FakeDc` for multi-step request/response tests.
- **Concurrent client loops**: wrap blocking client calls in a `fork` inside `scope` with `provide { std.sys.Net.Live, std.tasks.PoolTasks }`, letting the test thread act as the fake DC and joining the task before assertions. Use `errdefer task.cancel()` when the server side can fail with `?`.

## Conventions learned in the suite

- `assert` each fact separately; tests must be able to fail.
- Avoid conditional assertions that may skip checks; assert the branch too.
- Prefix intentionally unused bindings with `_`; avoid `.clone()` on string literals.
- For types with `Option` fields, annotate `Option<T>.None` when inference is ambiguous.
- `Result` matching on `std` values requires qualified variants in tuple contexts; use `match` for structured values.
- In tests, `?` fails the test with the produced error without an explicit `fails` row.

## CI gates

`.github/workflows/ci.yml` runs on pushes to `main`, pull requests and manual
dispatch, pinned to Blood 0.0.28. Documentation-only changes skip CI via
`paths-ignore` (`**/*.md`, `docs/**`, `LICENSE`, `blood-resource.json`,
`.gitignore`), so a docs-only commit is not CI-verified. The job runs:

1. `blood pkg fetch`
2. `blood pkg lock --frozen`
3. `blood check`
4. `blood test`
5. `blood lint` (the local finish gate uses `blood lint --format=compact`)
6. Build and run the `hello` example, checking `hello from bloodmt (MTProto layer 238)`. CI does not build `demo_flow` or `live_test_dc`; those are manual checks.
6. Build and run the `hello` example, checking `hello from bloodmt (MTProto layer 237)`. CI builds only `hello`; `demo_flow`, `live_test_dc` and `live_multi_dc` are manual checks (build all four before a release; live examples must print their disabled notice offline).

A separate `cache-prune.yml` workflow prunes Actions caches daily at 09:00 UTC
to the newest three entries.