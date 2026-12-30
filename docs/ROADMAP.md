# bloodmt roadmap

## Release status

### 1.1.0 — 2026-12-28

Current stable core release, 128 tests on Blood 0.0.25:

- Everything shipped in 1.0.0.
- File persistence helpers for `SessionPool` and `UpdatesState`.
- Expanded generated API closure coverage (`AuthLogOut` codec test, additional auth/help/updates/messages roots).
- Synchronized documentation, guides, metadata and package version.

### 1.0.0 — 2026-12-28

First stable release, 126 tests on Blood 0.0.25, pinned TL layer 237:

- TL parser/generator (flags/flags2, vectors, bare/boxed constructors) and generated codecs for core MTProto and API closure.
- Crypto: AES-256 ECB/IGE/CTR + `CtrStream`, MTProto 2.0 KDF/encrypt/decrypt, RSA PKCS#1 v1.5 + fingerprint, BigInt mod_pow/GCD/Miller-Rabin/Pollard rho/mod_inverse, constant-time equality.
- Auth: `req_pq_multi`/DH handshake state machine and exchange helpers; auth builders for sendCode/signIn/signUp/resendCode/cancelCode/importBotAuthorization/importAuthorization/exportAuthorization/logOut/resetAuthorizations.
- Transport: abridged, intermediate full/CRC framing, `TcpTransport`, obfuscated2 header/streams/`ObfuscatedTransport`.
- Session: encrypted requests/results/errors, containers, acks, bad salt/bad msg notifications, future salts, time offset, `new_session_created`, ping/pong, binary persistence, `SessionPool`, DC option tables.
- Updates: `UpdatesState` helpers and binary persistence, `getState`/`getDifference` builders.
- High-level blocking `bloodmt.Client` and `ObfuscatedClient`.
- Examples, CI pinned to Blood 0.0.25, smoke example.

## Versioning policy

`bloodmt` follows Semantic Versioning:

- **Patch (1.1.x)** — backward-compatible bug fixes and documentation corrections.
- **Minor (1.x.0)** — backward-compatible additions.
- **Major (x.0.0)** — breaking changes.

Every release updates `CHANGELOG.md`, `package.blood`, `blood-resource.json`, README status and this roadmap.

## Post-1.1 backlog (additive, 1.x)

### Done on `main`, unreleased

The package version is still `1.1.0`; the batches below are on `main` and will
ship in the next minor release. Test counts and closure counts in this section
are the current `main` totals (366 tests; 1,329 structs / 152 unions/enums; pinned TL layer 238).
are the current `main` totals (360 tests; 1,329 structs / 152 unions/enums).
ship in the next minor release, planned as `1.2.0` (version bump is a
maintainer decision, not yet done). Current `main` totals: **360 tests**
(350 in `tests/`, 8 in `tools/`, 1 in `src/`, 1 in `examples/`), closure
1,329 structs / 152 unions/enums. Prioritized remaining gaps for 1.2.0
(P0/P1/P2) live in [PLAN.md](PLAN.md).

- [x] SRP-6a (2FA) password flow: `account.getPassword`, SRP computations, `auth.checkPassword`, blocking login orchestration with typed outcomes and server-side SRP validation helpers.
- [x] WSS transport: `WssTransport`/`WssClient` over pinned `pkg/http` `WsConn` (raw binary WebSocket MTProto packets, TLS 1.3 `wss://`, fail-closed defaults, loopback tests).
- [x] `getDifference` decoding/loop, `getChannelDifference` builder/classifier, blocking updates runtime with per-channel state persistence and stale/duplicate protection.
- [x] Media upload/download: chunking, `UploadPlan`, `download_ranges`, save/getFile builders, `upload.File` decoding, `DownloadAssembler`, CDN get/reupload builders and decoders, CDN chunk decryption, SHA-256 `file_hashes` verification, blocking `upload_file`/`download_file` orchestration, optional concurrent multi-part upload (`parallel_upload_file`, independent sessions per worker), and concurrent multi-range download (`parallel_download_file`, PoolTasks width - 1, CDN redirect/hash verification, file-reference expiry recovery).
- [x] Reusable fake-DC harness (`bloodmt.test.FakeDc`) and loopback integration flows (RPC results/errors, updates difference loop, channel difference fetch, media upload/download, reconnect, typed RPC).
- [x] Auth extras: login-token QR builders/decoders and password-recovery request builders/decoders.
- [x] Blocking reconnect policy, multi-DC `DcPool` runtime helpers and reconnect-aware RPC (`rpc_reconnecting`/`connect_with_policy`); unsafe response-loss reconciliation remains the caller's responsibility.
- [x] Typed RPC result helpers with strict decoders, high-level pagination/action helpers and the offline `examples/demo_flow.blood` demo.
- [x] Opt-in live test-DC probe and multi-DC live suite (`src/live_probe.blood`, `examples/live_test_dc.blood`, `examples/live_multi_dc.blood`), disabled by default, unauthenticated handshake + `help.getConfig` per DC with per-DC reporting; deterministic audit/fuzz suites for codecs, framing, orchestration and the expanded closure.
- [x] TL API closure expansions #1-#7: messages history/dialogs/media/drafts/scheduled/search, contacts, channels (including full/admin/banned/admin-log/discussion), users, account profile/authorizations/notify settings, help.getAppConfig and upload file-hash roots, each with typed builders and typed RPC/decoders.
- [x] TL API closure expansions #1-#8: messages history/dialogs/media/drafts/scheduled/search, contacts, channels (including full/admin/banned/admin-log/discussion), users, account profile/authorizations/notify settings, help.getAppConfig and upload file-hash roots, each with typed builders and typed RPC/decoders.
- [x] Opt-in live test-DC probe/example (`src/live_probe.blood`, `examples/live_test_dc.blood`), disabled by default; deterministic audit/fuzz suites for codecs, framing, orchestration and the expanded closure.
- [x] Toolchain upgrade to Blood 0.0.27 (workspace pin, `package.lock`, CI setup-blood pin).
- [x] Entity cache + PeerRef addressing, pluggable session store (memory/file/string + Telethon interop), QR login, friendly iterators.
- [x] Concurrent pooled invoke actor, MessageBox update sequencing, typed event dispatch, typed RPC on every transport, RPC error classification + retry/flood policy.
- [x] IPv6 endpoints, SOCKS5/HTTP CONNECT proxies, MTProxy plain/`dd` transport (`ee` fake-TLS fails closed), parallel download with CDN/fileref recovery.
- [x] Bug-hunt audit fixes (full-frame CRC, bad_server_salt schema, CDN IV, container acks, envelope guards) and handshake correctness fixes.

### Pending (prioritized in PLAN.md)

- [ ] Full TL API closure beyond the current generated root subset.
- [~] Non-blocking/async client runtime (blocking reconnect, `DcPool`, parallel upload/download and pooled invoke actor are done; ping/keepalive, actor updates delivery and typed RPC over the actor remain).
- [ ] SQLite-backed `SessionStore`; MTProxy fake-TLS (`ee`) handshake.
- [ ] MessageBox/event socket wiring, album grouping/conversation-wait, audit follow-ups and deep crypto audit (tracked in `docs/PLAN.md`).
- [ ] P0 release mechanics for 1.2.0: maintainer version decision, version
      bump across package/resource/README/CHANGELOG, full gate + CI green on
      the tagged tree, generator determinism, all examples built, clean
      consumer install with documented `http` grants.
- [ ] P1: socket wiring for MessageBox/events (raw update payloads),
      typed RPC over the invoke actor with ping/keepalive and in-actor
      reconnect, deep crypto audit slice, remaining audit follow-ups.
- [ ] P2: MTProxy fake-TLS (`ee`) handshake, SQLite `SessionStore`, TL
      closure expansion #8+, album grouping/conversation-wait, authenticated
      live test-DC suite.

Items move into `docs/PLAN.md` when actively scheduled.
