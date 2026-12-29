# bloodmt development plan

Status: `v1.1.0` released; active development on Blood 0.0.26; pinned TL layer 237 (tdesktop `0828b3c1`). Legend: `[x]` done, `[~]` in progress, `[ ]` pending.

## Done

- [x] TL parser/generator (flags/flags2, vectors) and generated codecs for core MTProto and API closure (1,291 structs, 150 unions/enums).
- [x] Crypto: AES-256 ECB/IGE/CTR + continuous `CtrStream`, MTProto 2.0 KDF/encrypt/decrypt, RSA/PKCS#1 v1.5/fingerprint, BigInt mod_pow/GCD/Miller-Rabin/Pollard rho/mod_inverse, constant-time compare.
- [x] Auth: `req_pq_multi`/DH handshake state machine + simulated server vectors, exchange helpers, auth request builders (sendCode/signIn/signUp/resendCode/cancelCode/importBotAuthorization/importAuthorization/exportAuthorization/logOut/resetAuthorizations).
- [x] Transport: abridged/intermediate/full framing with CRC and incremental stream, `TcpTransport`, obfuscated2 header/streams/`ObfuscatedTransport`, loopback and fault tests.
- [x] Session: encrypted RPC/result/error, containers + `next_container`, acks, bad_server_salt, bad_msg_notification, future_salts codec/selection/apply, time offset, `new_session_created`, ping/pong, binary persistence + files, `SessionPool`, DC option tables.
- [x] Updates: `UpdatesState` helpers + binary/file persistence, `getState`/`getDifference` builders.
- [x] High-level blocking `bloodmt.Client` (plain TCP) and `ObfuscatedClient`; file persistence helpers for pool/state.
- [x] Examples, CI pinned to Blood 0.0.25 at the 1.1.0 baseline (now 0.0.26), documentation suite (README, getting started, API guide, cookbook, testing, design, roadmap, plan, changelog, security policy, devlog).

## Done on main (unreleased after 1.1.0)

- [x] SRP-6a (2FA): PH1/PH2 derivation, parameter validation, verifier/proof, `parse_account_password` and `check_password_request` with `auth.checkPassword` builder.
- [x] `apply_difference`, `fetch_difference_once` and `run_difference_loop` for updates difference states.
- [x] Upload/download helpers (`split_parts`, `join_parts`, `UploadPlan`, `download_ranges`, `save_file_part`, `save_big_file_part`, `get_file`, `decode_upload_file`) and upload.* API closure.
- [x] Channel difference request builder, response classifier and client fetch helper (`get_channel_difference`, `apply_channel_difference`, `fetch_channel_difference_once`) and updates.getChannelDifference closure.
- [x] Deterministic fake-DC harness (`bloodmt.test.FakeDc`) and loopback integration flows for updates difference loop, channel difference fetch, RPC results/errors, `new_session_created`, pong and media upload/download.
- [x] Download assembly and CDN helpers: `DownloadAssembler`, `DownloadChunk`/results, `CdnRedirectInfo`, `apply_fetched`, `get_cdn_file`/`reupload_cdn_file` builders, `decode_cdn_file`/`decode_file_hashes` decoders and generated API roots for `upload.getCdnFile`/`upload.reuploadCdnFile`.
- [x] Auth extras: `auth.exportLoginToken`/`importLoginToken`/`acceptLoginToken` builders and `decode_login_token`; `auth.requestPasswordRecovery`/`recoverPassword`/`checkRecoveryPassword` builders and `decode_password_recovery`; generator field sanitization for the `region` keyword; generated API roots for all six auth methods.
- [x] Test coverage for login-token/recovery builders, decoders and sanitizer; 166 tests passing.
- [x] Audit hardening and CDN hash verification; 182 tests passing.
- [x] Blocking reconnect/multi-DC runtime helpers: `ReconnectPolicy`, `DcEndpoint`, `DcPool` (connect main/download/upload, endpoint table, pooled reconnect) and `Client.reconnect`/`reconnect_with_policy` preserving session state.
- [x] TL API closure expansion #4: added `messages.getChats`/`getFullChat`/`getCommonChats`/`getUnreadMentions`/`getPinnedDialogs`/`getPeerSettings`, `channels.editTitle`, `contacts.getBlocked`/`search`/`deleteContacts`, `account.updateUsername`/`getPasswordSettings` roots with deterministic regeneration, typed builders and typed RPC/decoder wrappers; 234 tests passing.
- [x] Typed RPC result helpers over `Client`: shared `TypedRpcError` (`NoResponse`/`RpcError`/`MalformedResult`/`TrailingBytes`), strict result decoders and methods covering messages (send/sendMedia/forward/edit/delete/readHistory/history/dialogs/getMessages/getPeerDialogs/search), channels (create/invite/getParticipants/join/leave), contacts (getContacts/resolveUsername), users (getFullUser/getUsers) and account (getPassword/updateProfile/updateStatus); FakeDc positive and failure tests; 231 tests passing.
- [x] Per-channel updates state persistence: `ChannelUpdatesState`, deterministic sorted channel-state table codec (`encode_channel_states`/`decode_channel_states` + atomic file helpers), `UpdatesRuntime.channels` with `channel_state`/`set_channel_state`/`merge_channel_state`, combined runtime file with legacy fallback, and `run_channel_difference` tracking/saving per-channel pts after each batch with stale/duplicate rejection; 228 tests passing.
- [x] Deterministic audit/fuzz for v2 orchestration: SRP server verification/tamper checks, random auth payload decoder fuzz, random pts progression/duplicate/gap invariants, fuzzed updates/channel/state decoders and malformed Bool/trailing-byte guards; 224 tests passing.
- [x] TL API closure expansion #3: added messages.sendMedia/forwardMessages/search/getPeerDialogs/setTyping, channels.createChannel/inviteToChannel/getParticipants, account.updateProfile/updateStatus roots with deterministic regeneration and typed builders (`SendMediaOptions`, `ForwardMessagesOptions`, `CreateChannelOptions`, account builders); 220 tests passing.
- [x] High-level blocking updates runtime: `run_updates` (getState + sequential getDifference slices with events/state), `run_channel_difference`, `UpdatesRuntime` save/load hooks, `ProcessedUpdate` common update decoding and `apply_update` pts gap/duplicate detection; FakeDc tests for sequential batches, empty differences, pts gaps, channel differences, persistence and malformed responses; 217 tests passing.
- [x] End-to-end login/auth flow orchestration: `request_code`, `sign_in_with_code`, `check_password_login`, `login_with_code` with typed `AuthOutcome`/`AuthError`/`AuthStage`, SentCode channel/payment/success classification, SRP 2FA via deterministic server verifier/proof validation (`srp_compute_b`/`srp_server_expected_m1`/`srp_server_verify`) and FakeDc happy/2FA/signup/error/malformed tests; 213 tests passing.
- [x] Deterministic audit/fuzz hardening for new orchestration/reconnect code: UploadPolicy boundaries/plan validation, download_ranges coverage, ReconnectPolicy delay invariants, TL f64 bit patterns/vector guards, random malformed decoders and SHA-256 file hash range mutation checks; 209 tests passing.
- [x] Reconnect-aware blocking RPC: `Client.receive_events_status`, `RpcReconnectOutcome`/`DisconnectPhase`, `Client.rpc_reconnecting`, `DcPool.connect_with_policy` and `DcPool.rpc_reconnecting`; safe retry only when caller marks idempotent, reconnect-once without resend for unsafe response loss, FakeDc tests for drop-before/after response, policy exhaustion and endpoint switching; 201 tests passing.
- [x] High-level media transfer orchestration: `upload_file`/`upload_plan_file` with `UploadPolicy`/`UploadOutcome` and `download_file` with CDN redirect/reupload retry/decryption/hash verification returning `DownloadOutcome`; FakeDc end-to-end tests; 196 tests passing.
- [x] TL API closure expansion: added `messages.getHistory`/`getDialogs`/`getMessages`/`readHistory`/`deleteMessages`/`editMessage`, `contacts.getContacts`/`resolveUsername`, `channels.getChannels`/`joinChannel`/`leaveChannel` roots, deterministic regeneration and typed builders in `bloodmt.messages`/`contacts`/`channels`/`users` (including send_message/edit_message/delete_messages and user lookups); 204 tests passing.
- [x] CDN hash verification: `verify_file_hash`/`verify_file_hashes` (SHA-256 constant-time compare, fail-closed empty list), `CdnHashCheck` and `DownloadAssembler.check_cdn_hashes`; FakeDc CDN flow verifies redirect hashes over assembled plaintext.
- [x] WSS transport (`WssTransport`, `WssClient`, `WssConfig`) over `pkg/http` `WsConn` with raw binary WebSocket packets, TLS 1.3 `wss://` support, loopback RFC 6455 tests and fail-closed defaults; `package.blood`/`package.lock`/`workspace.blood` declare pinned `http` deps and capability grants.
- [x] Deterministic audit/fuzz hardening (`tests/audit_fuzz_tests.blood`): TL Writer/Reader truncation and malformed-length checks, generated double/Bool regressions, framing byte-by-byte/oversized/reserved-header checks, AES-CTR offset/carry invariants, session/pool/updates persistence fuzzing and DownloadAssembler interval-model properties; fixed TL `double` codec placeholder, non-strict generated Bool decoding and zero/reserved framing headers.
- [x] CDN fetch/reupload client helpers (`fetch_file_once`, `fetch_cdn_file_once`, `reupload_cdn_file_once`), offset-addressed `ctr_crypt_at`, CDN chunk decryption (`decrypt_cdn_chunk`, `DownloadAssembler.apply_cdn_chunk`) and counter-carry fix in AES-CTR; 169 tests passing.


- [x] Opt-in live test-DC harness (`src/live_probe.blood`, `examples/live_test_dc.blood`) disabled by default with env config validation and handshake/help.getConfig probe; frontier audit/fuzz tests for new decoders, pagination error recovery, parallel failure tie-break and config parsing; 254 tests passing.
- [x] Optional concurrent multi-part upload via `std.tasks.run_workers` with independent `Client`/session workers (`parallel_upload_file`/`RpcWorkerSpec`), deterministic outcome/failure mapping and FakeDc tests; 248 tests passing.
- [x] High-level blocking client ergonomics: `HistoryPaginator`/`DialogPaginator` cursors, `Client.send_text_message`/`send_media_message`/`edit_message_text`/`delete_messages_by_id`/`resolve_username_info`/`fetch_contacts`/`join_channel_action`/`leave_channel_action`/`fetch_channel_participants`, and runnable offline FakeDc example `examples/demo_flow.blood`; 245 tests passing.
- [x] TL API closure expansion #6 (channels/account/contacts/help): added `channels.getFullChannel`, `deleteChannel`, `editPhoto`, `editAdmin`, `editBanned`, `getAdminLog`, `setDiscussionGroup`, `getAdminedPublicChannels`, `account.getAuthorizations`, `resetAuthorization`, `getWebAuthorizations`, `resetWebAuthorization`, `getNotifySettings`, `updateNotifySettings`, `contacts.getStatuses`, `block`, `unblock`, `help.getAppConfig` roots with builders, strict typed decoders and FakeDc tests; closure 1,291 structs / 150 unions/enums; 257 tests passing.
- [x] TL API closure expansion #5 (content/messaging/upload): added `messages.uploadMedia`, `saveDraft`, `getAllDrafts`, `clearAllDrafts`, `getMessageEditData`, `getScheduledHistory`, `getScheduledMessages`, `sendScheduledMessages`, `deleteScheduledMessages`, `searchGlobal`, `getSearchCounters`, `getDocumentByHash`, `upload.getFileHashes`, `upload.getCdnFileHashes` roots, builders and typed RPC/decoders; 241 tests passing.
- [x] Orchestration v3 audit: random channel-state codec roundtrips/corruption, new closure builder/decoder fuzz and malformed payload rejection (238 tests total).

## In progress

- [x] Upgraded pinned toolchain to Blood 0.0.26 (`workspace.blood`, `package.lock`, CI setup-blood pin, docs/resource metadata); added `bloodmt.tools` as test dependency for codec-generator tests; check/test/lint/build (238 tests) and deterministic API regeneration green.

- [~] Non-blocking/client runtime expansion (blocking reconnect and multi-DC pool helpers done; full async runtime remains).

## Pending (post-1.1 backlog)

- [ ] Full TL API closure beyond current roots.
- [x] Reusable in-process fake-DC harness with loopback flows.
- [~] Opt-in live test-DC probe/example disabled by default done (`src/live_probe.blood`, `examples/live_test_dc.blood`); multi-DC live suite remains.
- [~] Non-blocking client runtime and reconnect policy: blocking reconnect/DcPool and optional parallel upload helper done; full async runtime remains.

## Gate for every batch

1. `blood check`
2. `blood test` (all tests green)
3. `blood lint --format=compact` (no warnings/errors)
4. `blood build bloodmt.examples.hello.main -o .tmp_build.exe` and remove binary
5. Update `CHANGELOG.md` (Unreleased or version section), docs and `docs/DEVLOG.md`
6. Commit and push; CI green
