# Changelog

All notable changes to `bloodmt` are documented in this file.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project follows [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added
- Entity cache and peer addressing in `bloodmt.peer`: `PeerId` (Bot API dialog-id packing), `PeerRef` conversions to `InputPeer`/`InputUser`/`InputChannel`, `PeerInfo`, and a bounded LRU `EntityCache` (default limit 5000, `std.SecureMap` HashDoS-safe indexes, self/pinned eviction protection) filled via `extend`/`extend_from_updates`/`extend_from_resolved` with empty/`min` constructors skipped. Username lookup and cache-first/fresh `resolve_username_cached`/`resolve_username_fresh`, deterministic strict binary persistence plus a session bundle embedding the unchanged session-state format.
- QR login flow in `bloodmt.auth`: pure `QrLoginState`/`QrLoginEvent`/`QrLoginAction` state machine (`qr_login_step`) covering export, waiting for scan, `updateLoginToken` re-export, DC migrate and `SESSION_PASSWORD_NEEDED` handoff; blocking drivers `qr_login_once`, `qr_login_poll` and `qr_login_import` over `Client` with SRP-6a completion via `check_password_login` when a password is supplied. New `AuthStage.ExportLoginToken`/`ImportLoginToken` stages.
- Pluggable session storage in `bloodmt.session`: `SessionData` (pool, home endpoint, session state, updates state) behind `SessionStore.memory()`/`SessionStore.file(path)` with `save`/`load`/`clear`; one versioned, SHA-256-checksummed envelope with fail-closed decoding, `bloodmt1:` string-session export/import, and Telethon string-session import/export (home DC, IPv4). SQLite-backed store deferred to its own batch (new dependency + capability grants).
- Friendly blocking API layer (`src/friendly.blood`): IterBuffer-style `MessageIter`/`DialogIter` item iterators over history/dialog paginators with optional total limit (final page request shrinks to what is needed), `collect` returning `TotalMessages`/`TotalDialogs` with server total and side entities, error-retry without cursor movement, and `Client.send_message`/`get_messages`/`iter_dialogs`/`forward_messages`/`read_history`/`set_typing`/`fetch_messages_by_id` wrappers; FakeDc tests for limit/total, error retry and wrapper request sequence (262 tests total).
- Concurrent pooled invoke (`src/invoke.blood`): `run_invoke_actor` owns a `Client` and drains a bounded submit queue (`InvokeHandle.submit`, fail-fast `QueueFull`/`Closed` with body back) into `msg_container` batches, correlates `rpc_result`/`rpc_error` by `req_msg_id` out of order, resends once after resendable `bad_msg_notification` (16/17/48), and resolves all pending replies as `Disconnected` on transport drop; linear `ReplyHandle` makes exactly-one answer a type property. `invoke_pooled` pipelines bodies over independent connections capped by `pool_width` (width - 1, keeping a slot for the waiting owner); `next_container_tracked` exposes inner msg_ids. FakeDc tests for batching/correlation, queue-full, disconnect, bad_msg resend, pool width and pooled order (265 tests total).
- Typed event dispatch in `bloodmt.events`: `build_event`/`build_events` classify TL updates into new/edit/delete message, callback query, inline query/send events with a `Raw` escape hatch; `event_from_processed` maps updates-runtime batches; data filters (`EventFilter`, kind/peer/user/outgoing/text/command/callback-prefix, all/any combinators); handler as a service (`bloodmt.events.Handler`) with `Dispatch.Continue`/`Stop`, non-fatal handler errors and `DispatchReport`; `Ignore` and recording test layers. No capturing closures — handler state is an explicit struct owned by the layer.
- Typed RPC on every transport: `ObfuscatedClient.rpc` (previously only `Client`/`WssClient` had raw `rpc`), shared `typed_rpc_outcome` mapping, and `rpc_typed(timestamp_ns, body, decode)` on `Client`, `ObfuscatedClient` and `WssClient` reusing the strict `decode_rpc_*` decoders without per-transport duplication; loopback tests for obfuscated2 and WebSocket result decoding and rpc_error propagation.
- `parallel_upload_file` opt-in `retries`: transport-lost parts (`NoResponse`) are re-sent on a fresh connection up to the given count; Rpc/Rejected/Malformed answers stay final. FakeDc drop-and-retry test.
- Typed RPC error classification and retry/flood policy in `bloodmt.mtproto`: `parse_rpc_error` -> `ParsedRpcError` (`FloodWait`/`SlowModeWait` with strict decimal parsing, `MigrateDc` for 303 phone/network/user/file/stats migration, `Auth` for known dead-session 401 messages, code-family variants, malformed suffixes as `Other`), `rpc_error_matches` exact/trailing-wildcard matching, and pure deterministic `RetryPolicy.decide(err, attempt, elapsed_ms)` honoring server waits exactly within threshold/caps, exponential capped backoff for server errors, migration surfacing, and no automatic retry for auth/bad-request/forbidden/not-found errors; 11 new tests in `tests/rpc_error_policy_tests.blood`.
- Telegram SRP-6a password helpers in `bloodmt.crypto`: `srp_sh`, `srp_ph1`, `srp_ph2`, `srp_generator_ok`, `srp_is_safe_prime`, `srp_validate_params`, `srp_verifier` and `srp_compute_proof` producing 256-byte `A` and `M1`.
- `auth.checkPassword` TL builder and `bloodmt.auth` password helpers: `parse_account_password`, `password_verifier` and `check_password_request`; generated API closure now includes `auth.checkPassword`.
- Updates difference support: `bloodmt.updates.apply_difference` decodes `updates.differenceEmpty/Difference/DifferenceSlice/DifferenceTooLong`, plus `fetch_difference_once` and `run_difference_loop` over `bloodmt.Client`.
- Reference-vector tests for SRP-6a and difference decoding/classification.
- Upload/download helpers in `bloodmt.upload`: `split_parts`, `join_parts`, `join_parts_checked`, `valid_part_size`, `UploadPlan`/`UploadChunk`, `download_ranges`/`DownloadRange`, `save_file_part`, `save_big_file_part`, `get_file` and `decode_upload_file` (`FetchedFile`).
- Generated API closure extended with `upload.saveFilePart`, `upload.saveBigFilePart` and `upload.getFile` codecs and `UploadFileUnion` types.
- Tests for chunk splitting/joining, upload planning, builders validation, download ranges and upload.File decoding.
- Channel difference support: `bloodmt.updates.get_channel_difference` builder and `apply_channel_difference` classifier for `updates.channelDifferenceEmpty`, `ChannelDifferenceTooLong` and `ChannelDifference` payloads; generated API closure extended with `updates.getChannelDifference`.
- Tests for channel difference request encoding, empty/difference/TooLong classification and malformed payload rejection.
- Deterministic fake-DC test harness `bloodmt.test` (`test_auth_key`, `FakeDc.bind`/`accept`/`close`, `FakeDcConn.recv_request`/`send_payload`/`send_rpc_result`/`send_rpc_error`/`send_updates`/`send_new_session_created`/`send_pong`).
- `bloodmt.updates.fetch_channel_difference_once` client helper driving `updates.getChannelDifference` through `Client.rpc`.
- Loopback integration tests covering encrypted RPC results/errors, `new_session_created`, pong, `run_difference_loop` Slice/Finished/TooLong/error/LimitReached paths, `fetch_channel_difference_once` and media upload/download requests over FakeDc.
- Download assembly helpers in `bloodmt.upload`: `DownloadAssembler`, `DownloadChunk`, `DownloadChunkResult`, `DownloadApplyResult`, `CdnRedirectInfo.is_valid`, `add_chunk`, `apply_fetched`, `set_redirect` and `assemble` with bounds, overlap and completeness validation.
- CDN upload helpers: `get_cdn_file` and `reupload_cdn_file` request builders with validation; `decode_cdn_file` (`CdnFileResponse.Data/ReuploadNeeded/Invalid`) and `decode_file_hashes` response decoders; `upload.File` CDN redirect decoding now preserves `file_hashes`.
- Generated API closure extended with `upload.getCdnFile` and `upload.reuploadCdnFile` codecs and `UploadCdnFileUnion`.
- Tests for download assembly, CDN builders/decoders and FakeDc download flow.
- Auth extras: login-token builders `export_login_token`, `import_login_token`, `accept_login_token` and `decode_login_token` for `auth.LoginToken` token/migrate/success variants; password-recovery builders `request_password_recovery`, `recover_password`, `check_recovery_password` and `decode_password_recovery` for `auth.PasswordRecovery`.
- Generated API closure extended with `auth.exportLoginToken`, `auth.importLoginToken`, `auth.acceptLoginToken`, `auth.requestPasswordRecovery`, `auth.recoverPassword` and `auth.checkRecoveryPassword` (1,075 structs, 131 unions/enums at that batch).
- Tests for login-token/password-recovery builders, response decoders and keyword sanitization.
- CDN stream helpers: `ctr_crypt_at(key, iv, offset, data)` in `bloodmt.crypto`; `decrypt_cdn_chunk(info, offset, data)` and `DownloadAssembler.apply_cdn_chunk(offset, encrypted)` in `bloodmt.upload` decrypt CDN chunks with stored redirect metadata and assemble them.
- Blocking CDN client helpers: `fetch_file_once`, `fetch_cdn_file_once` and `reupload_cdn_file_once` over `bloodmt.Client`.
- Tests for offset AES-CTR, CDN chunk decryption/assembly, counter carry and FakeDc fetch/reupload flow.
- Deterministic audit/fuzz hardening tests (`tests/audit_fuzz_tests.blood`): fixed-seed TL scalar/bytes roundtrips, malformed length and truncation rejection, framing byte-stream and random-input checks, AES-CTR multi-offset/carry checks, session/pool/updates persistence roundtrips/corruption, and DownloadAssembler random interval invariants (176 total).
- TL codec now includes IEEE-754 `write_f64`/`read_f64`; generated codecs encode/decode `double` fields faithfully and reject unknown `Bool` constructors.
- WSS transport: `bloodmt.transport.WssTransport`/`WssConfig` and `bloodmt.WssClient` over `pkg/http` `WsConn`, carrying one raw MTProto packet per binary WebSocket message with TLS 1.3 for `wss://`, configurable frame/timeouts, auto-pong handling and fail-closed insecure/private-IP defaults.
- Added pinned `http` dependency in `package.blood`/`package.lock` with `schedule`/`tls`/`tls.io` capability grants in `workspace.blood` and explicit capability grants on the `bloodmt` dependency in `examples/package.blood`.
- WSS loopback tests for binary framing/Ping skipping, fail-closed defaults, invalid payload/text rejection, RPC over `WssClient` and `wss://` TLS ClientHello emission (234 total).
- CDN hash verification helpers in `bloodmt.upload`: `verify_file_hash`, `verify_file_hashes` (constant-time SHA-256 range checks, fail-closed on empty lists), `CdnHashCheck` and `DownloadAssembler.check_cdn_hashes`; tests cover valid/invalid/incomplete/missing metadata and FakeDc CDN plaintext verification.
- Blocking reconnect and multi-DC helpers: `ReconnectPolicy` (validated deterministic capped backoff), `DcEndpoint`/`DcPool` (endpoint table, pooled main/download/upload connects, pooled reconnect), `Client.reconnect` (connect-then-swap preserving session state) and `Client.reconnect_with_policy`.
- TL API closure expanded with `messages.getHistory`, `messages.getDialogs`, `messages.getMessages`, `messages.readHistory`, `contacts.getContacts` and `channels.getChannels`; typed builders in `bloodmt.messages`, `bloodmt.contacts` and `bloodmt.channels`; generated API closure then totaled 1,099 structs and 136 unions/enums.
- High-level blocking media orchestration in `bloodmt.upload`: `upload_file`/`upload_plan_file` with `UploadPolicy`, `UploadPlan.total_bytes`/`needs_big`, part validation, saveFilePart/saveBigFilePart selection, Bool response validation and `UploadOutcome`; `download_file` iterating ranges with CDN redirect, `ReuploadNeeded` retry loop, `update_redirect_hashes`, chunk decryption and final hash verification returning `DownloadOutcome`.
- FakeDc end-to-end tests for small/big multi-part uploads, malformed/rejected/RPC-error upload outcomes, multi-range non-CDN downloads, CDN reupload retry, invalid CDN/file responses, hash mismatch and retry-limit exhaustion.
- Reconnect-aware blocking RPC helpers: `Client.receive_events_status`, `DisconnectPhase`, `RpcReconnectOutcome`, `Client.rpc_reconnecting` (safe retry on policy only for `retry_safe` requests; reconnect-once without resend on unsafe response/send failure), `DcPool.connect_with_policy` (safe setup retries) and `DcPool.rpc_reconnecting`; tests cover disconnect before/after response, policy exhaustion and pool endpoint switching.
- Deterministic orchestration/reconnect audit tests: fixed-seed UploadPolicy boundary/plan validation checks, random download_ranges coverage and alignment, random capped ReconnectPolicy delay monotonicity, IEEE-754 f64 bit-pattern roundtrips, generated TL vector-count guard and malformed decoder fuzz loops, and random SHA-256 file hash range mutation checks.
- Blocking login/auth flow orchestration in `bloodmt.auth.flow`: `AuthOutcome`/`AuthError`/`AuthStage`/`AuthSentCodeInfo`, `request_code`, `sign_in_with_code`, `check_password_login`, `login_with_code`; SentCode App/SMS/Call/FlashCall/MissedCall/EmailCode/SetUpEmailRequired/FragmentSms/FirebaseSms/SmsWord/SmsPhrase classification, payment-required and SentCodeSuccess authorization handling, sign-up required and 2FA SRP flow via `account.getPassword`/`auth.checkPassword`; `account.get_password` builder; server SRP helpers `srp_compute_b`/`srp_server_expected_m1`/`srp_server_verify`; FakeDc tests for happy path, 2FA verifier/proof validation, PasswordNeeded, SignUpRequired, RPC errors and malformed responses.
- High-level blocking updates runtime in `bloodmt.updates`: `UpdatesRuntime` (save/load persistence hooks), `run_updates` (getState + getDifference Slice/Finished/Empty/TooLong loop with `UpdatesRunOutcome` and `ProcessedUpdate` events), `run_channel_difference` (multi-batch channel difference loop), `ProcessedUpdate` decoding for messages/edits/deletes/read-history/channel updates, `apply_update` pts gap/duplicate checks and `apply_difference_batch`/`apply_channel_difference_batch` strict decoders; FakeDc tests for sequential batches, empty differences, pts gaps, channel differences, persistence and malformed/RPC failures.
- Deterministic auth/updates audit tests: SRP server proof verification/tampering/length checks, random and truncated auth decoder fuzz, random pts progression/duplicate/gap invariants, fuzzed Update/Difference/ChannelDifference/State decoders, strict trailing-byte and invalid Bool guards.
- Per-channel updates state persistence: `ChannelUpdatesState`/`ChannelPtsMerge`, deterministic sorted `encode_channel_states`/`decode_channel_states` and atomic standalone file helpers; `UpdatesRuntime.channels` with `channel_state`/`set_channel_state`/`merge_channel_state`, combined runtime persistence format with legacy global-only fallback; `run_channel_difference` now takes/updates `UpdatesRuntime`, uses stored per-channel pts, persists after each batch via optional `save_path`, rejects stale lower pts (`StalePts`) and preserves state on duplicates; FakeDc restart/multi-batch/stale/duplicate/malformed tests.
- Typed blocking RPC result helpers (`src/typed_rpc.blood`): `TypedRpcError` (`NoResponse`/`RpcError`/`MalformedResult`/`TrailingBytes`), strict generated result decoders and Client methods for messages send/sendMedia/forward/edit/delete/readHistory/getHistory/getDialogs/getMessages/getPeerDialogs/search, channels create/invite/getParticipants/join/leave, contacts getContacts/resolveUsername, users getFullUser/getUsers and account getPassword/updateProfile/updateStatus; FakeDc positive, RPC-error, malformed, trailing-bytes, vector-guard and no-response tests.
- TL API closure expanded with `messages.getChats`, `messages.getFullChat`, `messages.getCommonChats`, `messages.getUnreadMentions`, `messages.getPinnedDialogs`, `messages.getPeerSettings`, `channels.editTitle`, `contacts.getBlocked`, `contacts.search`, `contacts.deleteContacts`, `account.updateUsername` and `account.getPasswordSettings` (+2,284 lines, closure now 1,179 structs / 145 unions/enums); typed builders and matching typed RPC/result decoders; tests for builder encoding and strict decoders.
- TL API closure expanded with `messages.uploadMedia`, `messages.saveDraft`, `messages.getAllDrafts`, `messages.clearAllDrafts`, `messages.getMessageEditData`, `messages.getScheduledHistory`, `messages.getScheduledMessages`, `messages.sendScheduledMessages`, `messages.deleteScheduledMessages`, `messages.searchGlobal`, `messages.getSearchCounters`, `messages.getDocumentByHash`, `upload.getFileHashes` and `upload.getCdnFileHashes`; typed builders (`SaveDraftOptions`, `SearchGlobalOptions`) and typed RPC/result decoders (closure now 1,195 structs / 145 unions/enums).
- High-level blocking client ergonomics: `HistoryPaginator`/`DialogPaginator` with cursor-based `next_page` and done/no-RPC termination, `Client.send_text_message`, `send_media_message`, `edit_message_text`, `delete_messages_by_id`, `resolve_username_info`, `fetch_contacts`, `join_channel_action`, `leave_channel_action`, `fetch_channel_participants`; runnable offline FakeDc demo example `bloodmt.examples.demo_flow`; FakeDc pagination/action/error tests.
- Optional concurrent multi-part upload using `std.tasks.run_workers`: `parallel_upload_file`/`RpcWorkerSpec` with one independent `Client`/session per worker, round-robin parts, `UploadPolicy` small/big selection, deterministic failure reporting and validation; FakeDc tests for success, big policy, invalid specs/plans, connect failure and rejection.
- Opt-in live test-DC probe: `bloodmt.live.parse_live_config`/`probe_live_test_dc` (disabled unless `BLOODMT_LIVE_TEST_DC=1`; required addr/RSA-key hex env, optional port/timestamp; handshake + `help.getConfig` with BadServerSalt retry) and offline-safe `examples/live_test_dc.blood`; frontier audit/fuzz tests for new decoders, pagination error recovery, parallel failure tie-break and config parsing.
- Concurrent multi-range download `parallel_download_file`/`ParallelDownloadOptions`/`ParallelDownloadOutcome` over `std.tasks` with one independent `Client`/session per worker, round-robin ranges, concurrency bounded by PoolTasks width - 1, per-worker CDN redirect/reupload handling, final SHA-256 `file_hashes` verification, and FILE_REFERENCE_EXPIRED recovery via a caller-supplied refreshed location; helpers `bloodmt.mtproto.is_file_reference_expired`, `bloodmt.upload.file_reference_of`/`with_file_reference` and `parallel_download_concurrency`; FakeDc tests for parallel ranges, fileref recovery/expiry, CDN redirect + hash verification/rejection, width bounds and validation (267 tests total).
- Opt-in multi-DC live suite in `bloodmt.live`: `parse_live_suite_config` (disabled unless `BLOODMT_LIVE_MULTI_DC=1`; `BLOODMT_LIVE_DCS` comma list of test-DC ids or explicit `id:ipv4[:port]` endpoints, duplicate/limit validation, shared RSA key env), `run_live_suite` (sequential unauthenticated handshake + `help.getConfig` per DC, distinct deterministic nonces, one failure never stops the rest), `suite_summary`/`suite_all_ok`/`format_suite_report` (per-DC lines plus `live suite: ok/total ok`), and `examples/live_multi_dc.blood` (offline disabled notice by default; exit 0 only when every DC passes, 1 on probe failure, 2 on misconfiguration). Offline tests cover parsing, summary and report formatting; CI unchanged and never touches the network.
- TL API closure expanded (channels/account/contacts/help batch): `channels.getFullChannel`, `deleteChannel`, `editPhoto`, `editAdmin`, `editBanned`, `getAdminLog`, `setDiscussionGroup`, `getAdminedPublicChannels`, `account.getAuthorizations`, `resetAuthorization`, `getWebAuthorizations`, `resetWebAuthorization`, `getNotifySettings`, `updateNotifySettings`, `contacts.getStatuses`, `block`, `unblock`, `help.getAppConfig`; typed builders and strict RPC/decoders (closure now 1,291 structs / 150 unions/enums; 257 tests total).
- TL API closure expanded (message interaction/channels/help batch #7): `messages.sendMultiMedia`, `sendReaction`, `getMessagesViews`, `getMessageReactionsList`, `readMessageContents`, `readMentions`, `getReplies`, `getDiscussionMessage`, `updatePinnedMessage`, `unpinAllMessages`, `deleteHistory`, `channels.getMessages`, `readHistory`, `getParticipant`, `checkUsername`, `updateUsername`, `exportMessageLink`, `deleteHistory`, `toggleSlowMode`, `help.getCdnConfig`, `getSupport`, `getTermsOfServiceUpdate`, `getAppUpdate`, plus builders for the already-rooted `help.getNearestDc`/`getConfig`; typed builders and strict RPC/decoders (closure now 1,329 structs / 152 unions/enums; 262 tests total).

- IPv6 support: `DcEndpoint` now carries `std.sys.IpAddr` with validated `v4`/`v6` constructors and `socket_addr()`; `from_option` parses IPv4/IPv6 literals (bracketed IPv6 allowed) and rejects hostnames/unspecified addresses. `TcpTransport.connect_addr`, `ObfuscatedTransport.connect_addr`, `Client.connect_addr`/`reconnect_addr`/`reconnect_with_policy_addr`/`rpc_reconnecting_addr`, `ObfuscatedClient.connect_addr` and `DcPool` connects work over IPv6; existing IPv4 entry points remain.
- SOCKS5 and HTTP CONNECT proxies (`bloodmt.transport.ProxyConfig`, `ProxyTarget`, `connect_via`) with pure fail-closed handshake codecs, optional username/password (RFC 1929) and Basic auth, domain or IP targets (including IPv6), and preservation of bytes tunneled past the proxy reply.
- MTProxy: `parse_mtproxy_secret`/`parse_mtproxy_secret_bytes` for plain, `dd` randomized and `ee` fake-TLS secrets (hex or base64/base64url), `init_mtproxy_header` with SHA-256 secret-derived keys and signed DC id, `MtProxyTransport` for plain (intermediate/abridged) and `dd` secrets, and `TransportKind.RandomizedIntermediate` framing. Fake-TLS (`ee`) connecting fails closed until the handshake is implemented.
- Tests for IPv6 endpoint parsing/validation and loopback, proxy config/codec validation, SOCKS5/HTTP loopback tunneling, MTProxy secret parsing/header derivation and randomized framing (271 total).

- MessageBox update sequencing in `bloodmt.updates`: pure `MessageBox` state machine with explicit monotonic clock, account/secret/channel entries, batch sorting by `pts - pts_count`, duplicate dropping, 0.5s possible-gap buffering with self-resolution or escalation to difference, `seq`/`seq_start` gap detection, 15-minute silence deadlines, `updatesTooLong`/`UpdateChannelTooLong` handling, own-update feeding from RPC results (`feed_own_updates`, `feed_affected_history`) with socket-copy dedupe, bounded gap buffers, and `UpdatesRuntime` seed/sync helpers; deterministic fake-clock tests.

### Changed
- Upgraded the pinned Blood toolchain to 0.0.26: `workspace.blood`, `package.lock` (all Blood packages at commit `5e39bf1df33b6f948a10ad29dc8060682bf0233d`, `refs/tags/v0.0.26`), CI `setup-blood` pin, `blood-resource.json` and current docs. Declared `bloodmt.tools` in `package.blood` `test_deps` for 0.0.26's undeclared-dependency check.
- Documentation accuracy sync: README/SECURITY toolchain and SRP/WSS status, complete module/example/builder lists, corrected COOKBOOK updates-runtime recipe, CI paths-ignore and manual example checks in TESTING, schema provenance entrypoints, and chronological PLAN/ROADMAP/CHANGELOG batch history.

### Fixed
- Difference recovery completeness: `recover_updates` resumes `getDifference` from the persisted pts/qts/date/seq after a restart (seeding with `getState` only for an all-zero state) and persists the runtime after every applied batch; `differenceTooLong` now advances and persists pts instead of leaving the stale position to repeat forever, and `channelDifferenceTooLong` merges/persists the dialog pts and timeout with the latest messages as events. Persisted state decoding rejects negative fields. `unsafe_rpc_next_step` encodes the unsafe-RPC reconciliation rule in code. `DifferenceStep.TooLong`/`DifferenceLoopResult.TooLong`/`ChannelDifferenceStep.TooLong` gained the advanced state/pts; `run_updates` now also requires `std.sys.Fs`.
- TL code generator sanitizes the `region` Blood keyword in generated field names (`region_`), fixing codegen for `authorization` schema fields.
- AES-CTR counter increment wraps `0xFF` bytes without trapping in `ctr_crypt`, `CtrStream.apply` and `ctr_crypt_at`.
- Framing rejects zero-length payloads in encode/decode and reserved abridged header bytes (`0x80..0xEE`); generated TL `double` fields no longer encode as zero placeholders.
- Handshake result now carries the real `server_time` from `ServerDHInnerData` instead of `0`, and `dh_gen_retry`/`dh_gen_fail` answers fail the handshake instead of finishing with an unaccepted auth key; restart with fresh nonces/DH secret to retry.
- `encode_pool` writes auth keys sorted by DC id, so equal `SessionPool` values encode identically regardless of insertion order.
- Corrected the `advance_pts` doc comment: it advances `pts` only, `qts` is tracked separately.

## [1.1.0] - 2026-12-28

Additive release on Blood 0.0.25. Suite: **128 tests**.

### Added
- File persistence helpers `save_pool_file`/`load_pool_file` for `SessionPool` and `save_state_file`/`load_state_file` for `UpdatesState`.
- Test covering `SessionPool` and `UpdatesState` binary/file roundtrips in a temporary directory.
- Generated TL API coverage test for `AuthLogOut` encoding/decoding; expanded generator roots for `help.getConfig`, `auth.sendCode`, `auth.signIn` and related auth/updates/messages methods.

### Changed
- `package.blood` and `blood-resource.json` declare version `1.1.0`; install command references `@v1.1.0`; toolchain metadata references Blood `0.0.25`.
- Expanded documentation set with getting-started, API guide, cookbook, testing guide, security policy and consolidated release notes.

### Fixed
- Aligned generated count references and roadmap/plan status with the expanded API closure.
- Corrected changelog ordering and removed the stale duplicate release summary.

## [1.0.0] - 2026-12-28

First stable release on Blood 0.0.25, pinned to TL layer 237. Suite: **126 tests**.

### Added

#### TL layer and generator
- Pinned `schema/api.tl` and `schema/mtproto.tl` snapshots with provenance and deterministic TL parser/generator supporting flags, flags2, vectors and bare/boxed constructors.
- Generated codecs for the core MTProto layer and API closure (`src/generated/mtproto.blood`, `src/generated/api.blood`).

#### Cryptography
- AES-256 ECB block operations, IGE encrypt/decrypt, CTR mode and continuous `CtrStream`.
- MTProto 2.0 message key, AES key/IV derivation, payload encryption/decryption and auth-key ids.
- RSA PKCS#1 v1.5, Telegram padding and key fingerprints.
- BigInt modular exponentiation, GCD, Miller-Rabin probable prime test, Pollard rho factoring, modular inverse, big-endian conversions.
- Constant-time equality helper.

#### Authentication
- `req_pq_multi`/DH handshake state machine and exchange helpers with simulated server vectors.
- Request builders for `auth.sendCode`, `signIn`, `signUp`, `resendCode`, `cancelCode`, `importBotAuthorization`, `importAuthorization`, `exportAuthorization`, `logOut` and `resetAuthorizations`.

#### Transports
- Abridged, intermediate and full (CRC32) framing with incremental `FrameStream`.
- Blocking `TcpTransport` over `std.sys.Net`, including loopback and fault tests.
- Obfuscated2 header bootstrap, continuous streams and `ObfuscatedTransport`.

#### Session and MTProto
- Encrypted RPC requests, results and errors; containers, acknowledgements, bad server salt, bad message notifications, future salts, time-offset adjustment, ping/pong, `new_session_created` and server packet encoding.
- Binary session persistence and file helpers; `SessionPool` with binary persistence; production/test DC option tables.
- `RpcCallError` helpers for flood-wait inspection.

#### Updates and clients
- `UpdatesState` pts/qts/seq/date helpers with binary persistence and `getState`/`getDifference` request builders.
- High-level blocking `bloodmt.Client` (plain TCP) and `bloodmt.ObfuscatedClient` with RPC support over loopback.

#### Tooling, tests and docs
- Deterministic generators in `tools/`, comprehensive deterministic and loopback tests, CI pinned to Blood 0.0.25, smoke `hello` example, README, design notes, roadmap, plan and development log.

[Unreleased]: https://github.com/BlindMaster24/bloodmt/compare/v1.1.0...HEAD
[1.1.0]: https://github.com/BlindMaster24/bloodmt/compare/v1.0.0...v1.1.0
[1.0.0]: https://github.com/BlindMaster24/bloodmt/releases/tag/v1.0.0