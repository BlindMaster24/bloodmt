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

- [x] SRP-6a (2FA) password flow: `account.getPassword`, SRP computations and `auth.checkPassword` — on main, unreleased.
- [x] WSS transport done on main (unreleased): `WssTransport`/`WssClient` over pinned `pkg/http` `WsConn` (raw binary WebSocket MTProto packets, TLS 1.3 `wss://`, fail-closed defaults, loopback tests).
- [~] Additional channels/account/contacts/help closure batch (`getFullChannel`, `editAdmin`, `getAdminLog`, authorizations, notify settings, statuses/block/unblock, `help.getAppConfig`) + typed RPC/decoders done on agent/mt (unreleased).
- [~] Typed RPC result helpers for the expanded closure and high-level pagination/action helpers + offline demo example (`examples/demo_flow.blood`) done on main (unreleased).
- [~] Optional concurrent multi-part upload (`parallel_upload_file` on `std.tasks.run_workers`, independent sessions per worker) done on agent/mt (unreleased); opt-in live test-DC harness and frontier audit/fuzz tests done on agent/mt (unreleased). Blocking updates runtime (`run_updates`/`run_channel_difference`/`UpdatesRuntime` persistence/events) plus per-channel state table persistence/resume/stale-pts protection done on main (unreleased). Auth flow orchestration (sendCode/signIn/SRP checkPassword typed outcomes, server SRP validation) done on main (unreleased). Full TL API closure beyond the current root subset: added messages.getHistory/getDialogs/getMessages/readHistory/deleteMessages/editMessage/sendMedia/forwardMessages/search/getPeerDialogs/setTyping, contacts.getContacts/resolveUsername, channels.getChannels/joinChannel/leaveChannel/createChannel/inviteToChannel/getParticipants, users and account profile/status/username/password-settings roots/builders, messages chats/full chat/common chats/mentions/pinned/peer settings, channels.editTitle and contacts blocked/search/delete, messages media/draft/scheduled/search-global/search-counters/document-by-hash and upload file-hash roots/builders on main (unreleased); full schema closure remains pending.
- [x] `getDifference` decoding/loop and `getChannelDifference` builder/classifier done on main (unreleased).
- [~] Media upload/download helpers done on main (unreleased): chunking, `UploadPlan`, `download_ranges`, save/getFile builders, `upload.File` decoding, `DownloadAssembler` assembly/CDN metadata, `getCdnFile`/`reuploadCdnFile` builders/decoders, CDN chunk decryption via offset AES-CTR and blocking `fetch_file_once`/`fetch_cdn_file_once`/`reupload_cdn_file_once` helpers; SHA-256 `file_hashes` verification (`verify_file_hash`/`verify_file_hashes`/`DownloadAssembler.check_cdn_hashes`) and blocking `upload_file`/`download_file` orchestration (small/big uploads, CDN redirect/reupload retry, decryption, hash verification) done on main (unreleased).
- [x] Reusable fake-DC harness (`bloodmt.test.FakeDc`) and loopback integration flows (RPC results/errors, updates difference loop, channel difference fetch, media upload) done on main (unreleased).
- [~] Opt-in live test-DC probe/example (`src/live_probe.blood`, `examples/live_test_dc.blood`) disabled by default done on agent/mt (unreleased); multi-DC live suite remains.
- [x] Auth extras done on main (unreleased): login-token QR builders/decoders and password-recovery request builders/decoders.
- [~] Blocking reconnect policy, multi-DC `DcPool` runtime helpers and reconnect-aware RPC (`rpc_reconnecting`/`connect_with_policy`) done on main (unreleased); multi-threaded/non-blocking client runtime remains. Unsafe RPC response-loss reconciliation remains caller responsibility.

Items move into `docs/PLAN.md` when actively scheduled.