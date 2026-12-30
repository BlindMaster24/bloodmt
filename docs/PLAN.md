# bloodmt development plan

Status: `v1.1.0` released; active development on Blood 0.0.28; pinned TL layer 238 (tdesktop `0828b3c1` + TDLib `48b4c4b` delta). Legend: `[x]` done, `[~]` in progress, `[ ]` pending.

## Done

- [x] TL parser/generator (flags/flags2, vectors) and generated codecs for core MTProto and API closure (1,018 structs / 122 unions/enums at v1.1.0; 1,391 / 159 on current `main`).
- [x] Crypto: AES-256 ECB/IGE/CTR + continuous `CtrStream`, MTProto 2.0 KDF/encrypt/decrypt, RSA/PKCS#1 v1.5/fingerprint, BigInt mod_pow/GCD/Miller-Rabin/Pollard rho/mod_inverse, constant-time compare.
- [x] Auth: `req_pq_multi`/DH handshake state machine + simulated server vectors, exchange helpers, auth request builders (sendCode/signIn/signUp/resendCode/cancelCode/importBotAuthorization/importAuthorization/exportAuthorization/logOut/resetAuthorizations).
- [x] Transport: abridged/intermediate/full framing with CRC and incremental stream, `TcpTransport`, obfuscated2 header/streams/`ObfuscatedTransport`, loopback and fault tests.
- [x] Session: encrypted RPC/result/error, containers + `next_container`, acks, bad_server_salt, bad_msg_notification, future_salts codec/selection/apply, time offset, `new_session_created`, ping/pong, binary persistence + files, `SessionPool`, DC option tables.
- [x] Updates: `UpdatesState` helpers + binary/file persistence, `getState`/`getDifference` builders.
- [x] High-level blocking `bloodmt.Client` (plain TCP) and `ObfuscatedClient`; file persistence helpers for pool/state.
- [x] Examples, CI pinned to Blood 0.0.25 at the 1.1.0 baseline (now 0.0.28), documentation suite (README, getting started, API guide, cookbook, testing, design, roadmap, plan, changelog, security policy, devlog).

## Done on main (unreleased after 1.1.0)

Batches are listed in commit order; test counts are the suite total after each
batch. Current `main`: 366 tests, closure 1,329 structs / 152 unions/enums, pinned TL layer 238.
batch. Current `main`: 360 tests, closure 1,329 structs / 152 unions/enums.
batch (branch-local totals, so they do not add up across parallel batches).
Current `main`: **360 tests** (350 in `tests/`, 8 in `tools/`, 1 in `src/`,
1 in `examples/`), closure 1,329 structs / 152 unions/enums.

- [x] SRP-6a (2FA) helpers and `auth.checkPassword`; updates difference decoding/loop (`apply_difference`, `fetch_difference_once`, `run_difference_loop`).
- [x] Upload/download helpers (`split_parts`, `join_parts`, `UploadPlan`, `download_ranges`, save/getFile builders, `decode_upload_file`) and upload.* API closure.
- [x] Channel difference builder/classifier, `fetch_channel_difference_once`, updates.getChannelDifference closure.
- [x] Deterministic fake-DC harness (`bloodmt.test.FakeDc`) and loopback flows for updates, channel difference, RPC and media requests.
- [x] Download assembly and CDN helpers (`DownloadAssembler`, CDN redirect metadata, get/reupload builders and decoders).
- [x] Auth extras: login-token and password-recovery builders/decoders; generator `region` keyword sanitization; 166 tests.
- [x] CDN fetch/reupload client helpers, offset-addressed `ctr_crypt_at`, CDN chunk decryption, AES-CTR counter-carry fix; 169 tests.
- [x] Deterministic audit/fuzz hardening: TL truncation/malformed guards, framing headers, double/Bool codec fixes; 176 tests.
- [x] WSS transport (`WssTransport`, `WssClient`, `WssConfig`) over `pkg/http` with pinned deps and capability grants; 180 tests.
- [x] CDN SHA-256 hash verification (`verify_file_hash(es)`, `DownloadAssembler.check_cdn_hashes`); 182 tests.
- [x] Blocking reconnect/multi-DC runtime (`ReconnectPolicy`, `DcEndpoint`, `DcPool`, `Client.reconnect`); 186 tests.
- [x] TL API closure expansion: messages history/dialogs/getMessages/readHistory, contacts.getContacts, channels.getChannels roots and builders; 189 tests.
- [x] High-level media transfer orchestration (`upload_file`/`download_file` with CDN redirect/reupload/hash verification); 196 tests.
- [x] Reconnect-aware blocking RPC (`rpc_reconnecting`, `connect_with_policy`, safe/unsafe retry semantics); 201 tests.
- [x] TL messaging/contact/user/channel builders (send/edit/delete message, join/leave channel, resolve username, user lookups); 204 tests.
- [x] Orchestration/reconnect audit: UploadPolicy boundaries, download_ranges, ReconnectPolicy, f64 bits, hash mutation; 209 tests.
- [x] End-to-end login/auth flow orchestration with typed outcomes and automatic SRP 2FA; 213 tests.
- [x] High-level blocking updates runtime (`run_updates`, `run_channel_difference`, `ProcessedUpdate`); 217 tests.
- [x] TL API closure expansion #3: messages media/forward/search/peer-dialogs/typing, channels create/invite/participants, account profile/status; 220 tests.
- [x] Auth/updates audit: SRP server verification, decoder fuzz, pts progression invariants; 224 tests.
- [x] Per-channel updates state persistence with combined runtime file, legacy fallback and stale/duplicate protection; 228 tests.
- [x] Typed RPC result helpers over `Client` with strict decoders and `TypedRpcError`; 231 tests.
- [x] TL API closure expansion #4: messages chats/full-chat/mentions/pinned/peer-settings, channels.editTitle, contacts blocked/search/delete, account username/password-settings; 234 tests.
- [x] Orchestration v3 audit: channel-state codec, expanded closure builder/decoder fuzz; 238 tests.
- [x] Upgraded pinned toolchain to Blood 0.0.28 (`workspace.blood`, `package.lock` at `c3b7430d145e`, CI setup-blood pin, docs/resource metadata; 0.0.27 migration added direct `tls`/`tls.Unaudited` and `bsqlite` `.Random`); WSS functions carry `tls.Tls` needs, docs synced; suite 439 tests; deterministic regeneration verified.
- [x] TL API closure expansion #5: messages uploadMedia/drafts/scheduled/search-global/document-by-hash, upload file hashes; 241 tests.
- [x] High-level blocking client ergonomics: paginators, action helpers, offline FakeDc demo example; 245 tests.
- [x] Optional concurrent multi-part upload via `std.tasks.run_workers` with independent sessions; 248 tests.
- [x] Opt-in live test-DC harness (disabled by default) and frontier audit/fuzz tests; 254 tests.
- [x] TL API closure expansion #6: channels full/admin/banned/admin-log/discussion, account authorizations/notify settings, contacts statuses/block, help.getAppConfig; 257 tests.
- [x] Parallel download with fileref recovery: `parallel_download_file` (width - 1 concurrency, per-worker CDN redirect/reupload, final hash verification, FILE_REFERENCE_EXPIRED recovery via refreshed location); 267 tests.
- [x] QR login flow: pure state machine plus blocking export/poll/import drivers with DC migrate and SRP 2FA handoff; 262 tests.
- [x] Friendly API expansion: get_me/reply/edit/delete/pin/unpin/react/search wrappers.
- [x] Friendly API layer: IterBuffer-style message/dialog item iterators with limit-aware paging and collect-with-total, send/forward/read/typing/fetch-by-id wrappers; 262 tests.
- [x] Concurrent pooled invoke first slice: actor-owned session, bounded submit queue with linear reply handles, container batching, msg_id correlation, bad_msg resend-once, disconnect resolution, `invoke_pooled` with width-1 worker cap; 265 tests.
- [x] Typed event dispatch: `bloodmt.events` builds typed events (new/edit/delete, callback, inline, raw escape hatch) from TL updates and runtime batches, data filters, handler service with Stop propagation and non-fatal errors, recorder test layer; 266 tests.
- [x] MessageBox update sequencing: pure state machine with 0.5s possible-gap buffering, pts sorting, seq checks, 15-minute silence deadlines and own-update feeding; 269 tests.
- [x] Socket wiring for MessageBox/events: `IncomingEvent.Updates`/`Other { ctor, payload }` surface raw payloads, raw TL updates ride `MessageBoxEvent`, and `run_socket_updates` feeds socket payloads through sequencing, dispatches typed events, fetches account/channel differences on needs/deadlines (interleaved updates queued), acks and persists; 366 tests.
- [x] Handshake correctness fixes: `HandshakeResult.server_time` carries the ServerDHInnerData value, `dh_gen_retry`/`dh_gen_fail` fail closed instead of finishing with a dead key, `encode_pool` writes keys sorted by DC id; 259 tests.
- [x] Difference recovery completeness: `recover_updates` resumes from persisted pts/qts/date/seq with per-batch persistence, account/channel TooLong advances and persists pts (dialog pts), persisted-state validation, `unsafe_rpc_next_step` reconciliation; 264 tests.
- [x] Multi-DC live suite: opt-in unauthenticated probe across DCs (`parse_live_suite_config`/`run_live_suite`/`suite_summary`/`format_suite_report`, `examples/live_multi_dc.blood` with per-DC report and exit codes), offline harness tests; 263 tests.
- [x] Entity cache + PeerRef (`bloodmt.peer`): bounded LRU cache with SecureMap indexes, username resolution, persistence/session bundle; 266 tests.
- [x] TL API closure expansion #8: messages createChat/editChatTitle/editChatPhoto/addChatUser/deleteChatUser/export+check+importChatInvite/migrateChat/startBot/getWebPagePreview, contacts importContacts/addContact/acceptContact/deleteByPhones/getSaved/resolvePhone, photos update+uploadProfilePhoto/deletePhotos/getUserPhotos/uploadContactProfilePhoto, help getInviteText/getRecentMeUrls/acceptTermsOfService/getDeepLinkInfo/getSupportName/getCountriesList/getTimezonesList; 363 tests.
- [x] TL API closure expansion #7: messages sendMultiMedia/sendReaction/views/reactions-list/read-contents/read-mentions/replies/discussion/pinned/unpin-all/deleteHistory, channels getMessages/readHistory/getParticipant/check+updateUsername/exportMessageLink/deleteHistory/toggleSlowMode, help getCdnConfig/getSupport/getTermsOfServiceUpdate/getAppUpdate plus getNearestDc/getConfig builders; 262 tests.
- [x] Pluggable session store (`bloodmt.session`): `SessionData` envelope (versioned, SHA-256-checksummed, fail-closed decode) behind memory/file `SessionStore`, `bloodmt1:` string sessions and Telethon string-session interop; 265 tests.
- [x] IPv6 DC endpoints (`DcEndpoint` on `std.sys.IpAddr`, `connect_addr` plumbing), SOCKS5/HTTP CONNECT proxy transport with fail-closed handshake codecs, MTProxy secret parsing (plain/`dd`/`ee`) and plain/`dd` transport with randomized intermediate framing; 271 tests.
- [x] Typed RPC on all transports (`ObfuscatedClient.rpc`, generic `rpc_typed` + `typed_rpc_outcome` over strict decoders) and opt-in parallel-upload per-part retry for transport loss; 260 tests.
- [x] Typed RPC error classification (`parse_rpc_error`, `rpc_error_matches`) and pure deterministic `RetryPolicy` (flood/slowmode waits honored within threshold/caps, server-error backoff, DC migration surfacing, non-retryable classes); 268 tests.
- [x] Bug-hunt audit fixes: full-transport CRC covers the length field, `bad_server_salt` parsed with its real schema, CDN IV construction, container inner acks, envelope/TL length guards, i64 pts/seq, download fragment splitting, parallel-upload ordering; integration fixes for session-store IPv6 home encoding and peer move semantics. Suite after integration: 360 tests.

## Release readiness for 1.2.0

The unreleased `main` volume is a minor release (`1.2.0`): additive features
plus the Blood 0.0.28 toolchain move. The version bump itself is a maintainer
decision and is deliberately not done in docs batches.

### P0 — must hold before tagging 1.2.0

- [ ] Maintainer decision to cut 1.2.0; then bump `package.blood`,
      `blood-resource.json`, README status/install tag, ROADMAP and the
      CHANGELOG `[Unreleased]` heading (version + date) in one commit.
- [ ] Full gate on the exact tagged tree: `blood check`, `blood test`
      (360 tests), `blood lint --format=compact`, hello build; CI green.
- [ ] Generator determinism re-verified on the tagged tree (both tlgen
      entrypoints, empty diff) and all examples built (`hello`, `demo_flow`,
      `live_test_dc`, `live_multi_dc`); live examples stay offline by default.
- [ ] Consumer install path verified from a clean workspace: `blood pkg add`
      with the documented transitive `http` grants/caps (README Install).
- [ ] SECURITY.md caveats still accurate (unaudited crypto/network, Blood
      pre-alpha stack); no "production-ready" wording anywhere.

### P1 — should land before or shortly after 1.2.0

- [ ] Socket wiring for MessageBox/events: surface raw update payloads from
      the receive path (`IncomingEvent` currently loses them as `Other`) and
      drive difference fetching/deadlines from the live loop.
- [ ] Typed RPC over the invoke actor, ping/keepalive race and in-actor
      reconnect (actor currently resolves pending as `Disconnected`).
- [ ] Deep crypto audit slice: SRP-6a/AES-IGE/CTR/RSA/DH against published
      vectors beyond the current test set; record results in SECURITY.md.
- [ ] Audit follow-ups not yet fixed: channel pts vs account pts handling,
      interleaved update handling, download redirect DC selection,
      difference non-progress guard, short-download gaps, PoolTasks width-1
      bound in parallel upload, session-pool validation.

### P2 — backlog (post-1.2, additive)

- [ ] MTProxy fake-TLS (`ee` secret) handshake; secrets parse/validate today
      but connecting fails closed.
- [ ] SQLite-backed `SessionStore` (memory/file/string stores done; needs
      `bsqlite` dependency + capability grants as its own reviewed batch).
- [ ] TL API closure expansion #8 and beyond, toward full closure of the
      pinned layer-237 schema.
- [ ] Album grouping and conversation-wait helpers for events; unify
      `EventPeer` with `PeerRef`.
- [ ] Authenticated live test-DC suite (current live suite is opt-in and
      unauthenticated only); never run live tests in CI by default.

## In progress

- [x] Invoke actor second slice: typed RPC over the actor (`wait_typed`/`into_typed`, `ActorTypedError`), idle keepalive ping racing the submit queue (pong correlated on next batch read), in-actor reconnect under `ReconnectPolicy` with no request replay; 363 tests.
- [~] Non-blocking/client runtime expansion (blocking reconnect, multi-DC pool, parallel upload and pooled invoke actor done; updates delivery from the actor remains).

## Pending (post-1.1 backlog)

- [ ] Full TL API closure beyond current roots.
- [x] SQLite-backed `SessionStore.sqlite(path)` over `pkg/bsqlite` (caps Clock/Fs/Stdio, consumer grants documented in README): same checksummed envelope as one row, `synchronous = FULL`, corrupt/non-SQLite file loads as `None`; 362 tests.
- [ ] MTProxy fake-TLS (`ee` secret) handshake; secrets parse/validate today but connecting fails closed.
- [~] Multi-DC live test suite (opt-in unauthenticated probe done).
- [~] Non-blocking client runtime (see In progress).
- [ ] MessageBox/event socket wiring: surface raw updates from `IncomingEvent` and drive difference fetching/deadlines from the live socket path.
- [ ] Album grouping and conversation-wait helpers for typed events; unify `EventPeer` with `PeerRef`.
- [ ] Audit follow-ups: channel pts feeding account pts, interleaved updates handling, download redirect DC selection, difference non-progress guard, short-download gap detection, PoolTasks width-1 bound in parallel upload, session-pool endpoint validation.
- [ ] Deep crypto audit (SRP-6a/AES-IGE/CTR/RSA/DH against vectors) before real-account use; see SECURITY.md.
- [~] Non-blocking/client runtime expansion (blocking reconnect, multi-DC pool, parallel upload/download and pooled invoke actor done; ping/keepalive, updates delivery from the actor and typed RPC over it remain — P1 above).

## Gate for every batch

1. `blood check`
2. `blood test` (all tests green)
3. `blood lint --format=compact` (no warnings/errors)
4. `blood build bloodmt.examples.hello.main -o .tmp_build.exe` and remove binary
5. Update `CHANGELOG.md` (Unreleased or version section), docs and `docs/DEVLOG.md`
6. Commit and push; CI green
