# bloodmt design

## Scope

`bloodmt` implements the MTProto 2.0 protocol layer for Telegram in Blood on top of `std`, with `pkg/http` (pinned in `package.lock`) used only for the WSS transport:

- TL schema parsing and deterministic code generation.
- Cryptography required by MTProto (AES-256 modes, MTProto 2.0 KDF, RSA/PKCS#1, BigInt operations).
- Plain DH authorization handshake and auth request builders.
- Transport framing (abridged, intermediate, randomized intermediate, full/CRC) over TCP, obfuscated2, SOCKS5/HTTP CONNECT proxies and MTProxy.
- Encrypted session layer (message ids, sequence numbers, acks, errors, salts, containers).
- Updates state persistence and difference request builders.
- Blocking high-level clients using `std.sys.Net`, `std.sys.Fs` and `pkg/http` for WebSocket/TLS.

## Protocol layer boundaries

```
schema/*.tl -> tools/tl_codegen -> src/generated/{mtproto,api}.blood
                                      ^
src/tl/codec -------------------------+  pure TL scalar I/O
src/crypto/*                            pure crypto transforms
src/auth/exchange, handshake           auth state machines
src/transport/framing, tcp, obfuscated, wss transport I/O + framing
src/mtproto/envelope, session, ...     protocol state + encryption
src/updates/*                          updates state, persistence, runtime
src/messages|channels|contacts|users|account|help  typed request builders
src/upload/*                           transfer planning + orchestration
src/client*.blood, typed_rpc, parallel_upload  convenience clients/helpers
src/test/fake_dc, live_probe           deterministic harness, opt-in probe
```

- Pure transforms (codecs, crypto, framing, builders) are separated from I/O (`TcpTransport`, `ObfuscatedTransport`, `Client`, file persistence).
- All fallible APIs declare `fails`; all I/O declares `needs`.
- No `std.Unsafe` is used.

## TL generation

- Generator parses TL definitions with `flags` and `flags2` bit fields and emits structs, encode/decode functions and union enums for bare/boxed constructors.
- `src/generated/mtproto.blood` covers the core MTProto types; `src/generated/api.blood` covers the configured API root closure (auth, account, users, help, updates, messages, contacts, channels and upload methods; roots are listed in `tools/tl_codegen.blood`). One root, `help.getNearestDc`, is generated for closure completeness but has no hand-written builder or typed RPC helper yet.
- Generated counts at v1.1.0: 1,018 structs and 122 unions/enums across both files; current unreleased closure: 1,391 structs and 159 unions/enums.
- Generation is deterministic from the pinned schema; never edit generated files by hand.

## Cryptography

- AES-256 is implemented in Blood (S-box/tables, key expansion, block ops) and wrapped into IGE, CTR and `CtrStream` for streaming obfuscated2 traffic.
- MTProto 2.0 encryption derives `msg_key` from SHA-256(auth_key[88..120] + plaintext) and AES key/IV from auth-key segments and `msg_key`; decryption mirrors this.
- RSA uses PKCS#1 v1.5 with Telegram padding and computes key fingerprints via SHA-1 of the DER key.
- BigInt operations support modular exponentiation, GCD, Miller-Rabin primality, Pollard rho factoring and extended-Euclidean modular inverse.
- Constant-time comparison avoids early-exit leaks.
- All cryptographic operations validate input lengths and return `Option` rather than panicking.

## Authentication

- The DH handshake is an explicit state machine (`HandshakeClient` + `handshake_step`) driven by decoded server responses, enabling deterministic tests without sockets.
- `perform_handshake` wires the state machine to `TcpTransport`.
- Auth request builders return TL-encoded payloads; callers wrap them in a session request or send them during login flows.
- Blocking login orchestration in `src/auth/flow.blood` drives auth.sendCode -> auth.signIn -> account.getPassword/auth.checkPassword: SentCode channels/payment/success are classified into typed `AuthOutcome` values, `SESSION_PASSWORD_NEEDED` triggers SRP-6a proof generation, and failures map to `AuthError` tagged by `AuthStage`. `srp_compute_b`/`srp_server_expected_m1`/`srp_server_verify` provide matching server-side verifier/proof validation for deterministic tests.

## Transports

- Framing is incremental: `FrameStream` buffers bytes, `push_bytes` appends and `take_frame` extracts one frame at a time. Malformed/oversized frames return `Invalid`.
- `TcpTransport` maps framing to `std.sys.Net` reads/writes with `RecvStatus`.
- Obfuscated2 derives two AES-CTR streams from 64 random bytes and a tag per Telegram's spec; `ObfuscatedTransport` sends the 64-byte header once and then runs abridged framing through the encrypted streams.
- `DcEndpoint` carries a `std.sys.IpAddr`, so DC endpoints, `TcpTransport.connect_addr`, `Client.connect_addr`/`reconnect_addr` and pooled connects work over IPv6 as well as IPv4; hostname DC hosts are rejected fail-closed (resolve explicitly first). Proxy support (`src/transport/proxy.blood`) separates pure SOCKS5/HTTP CONNECT handshake codecs from socket I/O in `connect_via`; configuration is re-validated before I/O so struct literals cannot bypass validation, credentials never appear in errors, and bytes tunneled past the proxy reply are preserved in the stream buffer. MTProxy (`src/transport/mtproxy.blood`) parses plain/`dd`/`ee` secrets (hex or base64) and derives header keys as SHA-256(random slice || secret) with framing tag and signed DC id at bytes 56..62; `dd` uses randomized intermediate framing. Intentional deviation: fake-TLS (`ee`) secrets are parsed/validated but connecting fails closed — Telethon silently drops the domain and downgrades, bloodmt does not.
- WSS: `WssTransport` wraps `http.WsConn` from `pkg/http` (pinned by `package.lock` to Blood v0.0.26). `pkg/http` supplies the RFC 6455 handshake/frame state machine, WebSocket TLS 1.3 layer (`pkg/tls`/`pkg/tls.io`), SSRF checks and masking RNG. MTProto over WebSocket carries one raw MTProto packet per binary message without an additional TCP length prefix; `WssTransport` validates non-empty 4-byte-aligned frames and maps text frames/control events to `RecvStatus`. TLS and insecure defaults are delegated to `WsDialConfig`; tests cover loopback `ws://` framing/RPC with `allow_insecure`/`allow_private_ips`, fail-closed defaults, and TLS ClientHello emission for `wss://`.

## Session

- `Session` tracks auth key, session id, salt, `MsgState`, padding seed and pending acks.
- `next_request` builds an encrypted envelope: assigns message id and seq no, serializes the inner payload, pads to a multiple of 16, encrypts with MTProto 2.0 and frames auth-key id/message id/salt/seq no.
- `receive_packet` decrypts using the embedded message id/key, verifies padding and updates salt from `new_session_created` and `bad_server_salt`; it returns typed `IncomingEvent` values (RPC results/errors, `Ack`, `Pong`, service notifications, raw TL `Updates { payload }`, and `Other { ctor, payload }` preserving unrecognized/malformed bytes), flattening containers into inner events and queueing content-related server message ids in `pending_acks` for `drain_acks`.
- Containers batch multiple inner messages; `drain_acks` emits `msgs_ack` for pending content-related server messages.
- `persist` encodes/decodes session state in a versioned binary format; `SessionPool` tracks per-DC auth keys with a versioned binary layout and atomic file helpers.
- `bloodmt.session` (`src/session/store.blood`) is the pluggable storage layer, following the Telethon/grammers session-interface idea in Blood idioms: an explicit `SessionStore` value (memory, file or SQLite) instead of a trait/ABC, since the codebase has no trait-based services yet. All stores share one versioned, SHA-256-checksummed `SessionData` envelope (tagged sections reusing the pool/session/updates codecs), so conversion between stores is lossless and corruption fails closed. Intentional deviations: the checksum is integrity-only, not authentication; string sessions are `bloodmt1:`-prefixed base64url of the full envelope (richer than Telethon's home-DC-only string, which is supported separately for interop, IPv4 only); the SQLite store (`SessionStore.sqlite(path)`, over `pkg/bsqlite` with Clock/Fs/Stdio caps granted transitively by consumers) keeps the envelope as a single row with `synchronous = FULL`, instead of Telethon-style per-entity tables, so all stores stay interchangeable.

## Updates

- `UpdatesState` tracks pts/qts/seq/date with ordering checks and advancement functions.
- State persistence uses a fixed little-endian binary layout matching session persistence style.
- `bloodmt.updates` builders create TL-encoded `updates.getState` and `updates.getDifference` requests.
- MessageBox sequencing (`src/updates/messagebox.blood`) is a pure state machine over account pts, secret qts and per-channel pts with an explicit caller-supplied monotonic clock: batches sort by `pts - pts_count`, possible gaps buffer for 0.5s and self-resolve or escalate to difference, `seq` gaps need account difference, entries silent for 15 minutes need difference, socket updates for entries being diffed are dropped, and own RPC-result updates (`feed_own_updates`, `feed_affected_history`) advance pts flagged `own` so socket copies dedupe. Intentional deviation from Telethon/grammers: no ambient loop time, channels or handler dispatch inside the box — callers own timers, difference fetching and event handling, and sync state to `UpdatesRuntime` for persistence. Socket wiring (`src/updates/socket.blood`, `run_socket_updates`) feeds raw socket payloads through the box, dispatches typed events from the raw TL update carried on each `MessageBoxEvent`, fetches account/channel differences on `needs_difference` (queueing interleaved socket updates during the RPC instead of dropping them), services expired gap/silence deadlines before blocking on a packet, acks content-related messages, and syncs/persists runtime state; channels without a configured difference target are reported unresolved and left marked. The explicit-clock design remains: a blocking receive cannot wake at a deadline, so the report's `next_deadline_ms` drives caller re-invocation.
- The blocking updates runtime (`src/updates/runtime.blood`) calls getState then loops getDifference slices/channel differences, applies UpdatesState, decodes common update payloads into `ProcessedUpdate` events, exposes `apply_update` pts gap/duplicate checks and `UpdatesRuntime` file save/load hooks including a deterministic per-channel state table (pts/timeout) updated and persisted after each channel batch with stale/duplicate protection.

## Clients

- `bloodmt.Client` pairs a `Session` with a `TcpTransport` (abridged). `send_body` calls `next_request` and sends the packet; `receive_events` reads one transport frame and decodes it; `rpc` loops up to 32 packets waiting for the matching result/error.
- `bloodmt.ObfuscatedClient` pairs a `Session` with `ObfuscatedTransport` (`connect`/`send_body`/`receive_events`/`rpc`/`rpc_typed`/`close`).
- `bloodmt.WssClient` does the same over `WssTransport` (WebSocket binary messages; TLS for `wss://`), including `rpc`.
- High-level ergonomics in `src/client_actions.blood`: blocking `HistoryPaginator`/`DialogPaginator` cursors and action helpers wrapping builders + typed RPC; `examples/demo_flow.blood` exercises them offline against FakeDc.
- Friendly layer in `src/friendly.blood`: IterBuffer-style `MessageIter`/`DialogIter` over the paginators (one buffered page, limit-aware final request, collect-with-total, error leaves cursor untouched) plus `send_message`/`forward_messages`/`read_history`/`set_typing`/`fetch_messages_by_id` wrappers. Deviation from Telethon/grammers: iterators are explicit state structs taking `mut client` + timestamp per call — no ambient client, capturing closures or async stream.
- Typed RPC helpers in `src/typed_rpc.blood` wrap `rpc` on all three clients (`rpc_typed`) with strict generated decoders and shared `TypedRpcError` mapping (`NoResponse`/`RpcError`/`MalformedResult`/`TrailingBytes`).
- Blocking media helpers (`bloodmt.upload.upload_file`/`download_file`), reconnect-aware RPC (`Client.rpc_reconnecting`), auth login orchestration and the updates runtime compose these clients without hiding transport ownership; typed outcome enums report protocol vs transport vs malformed-response states.
- The three clients are blocking; concurrency is opt-in and explicit (parallel upload/download workers, pooled invoke actor), each worker owning an independent session. Callers own connection lifecycle and reconnection policy.
- Event dispatch (`src/events.blood`) deviates from Telethon/grammers handler registration on purpose: Blood stored closures cannot capture, so the handler is a service (`bloodmt.events.Handler`) implemented by a layer with explicit state, filters are plain data, and unclassified updates surface as `Event.Raw`. Sequential dispatch with `Dispatch.Stop` propagation; handler errors are counted, not fatal.

## Design decisions

- **No runtime reflection**: TL types are compile-time structs/unions generated from schemas.
- **Explicit state**: session, handshake, msg state and updates state are plain structs that can be serialized and tested.
- **Fail-soft parsing**: decoders return `Option`/`TlError` instead of panicking; callers decide how to handle malformed input.
- **Fake DC testing**: `encode_server_packet`, `encode_new_session_created`, `encode_pong` and other builders allow a loopback fake server (including `bloodmt.test.FakeDc`) to exercise clients without network access.
- **Transport dependency boundary**: WSS uses the pinned `pkg/http` package rather than duplicating RFC 6455/TLS; `package.blood` declares the `http` dependency with host capability grants in `workspace.blood`, and downstream packages using WSS grant the corresponding capability set to `bloodmt`.

## Security considerations

- Crypto and networking are built on Blood's pre-alpha stack and have not undergone external auditing.
- Secrets (auth keys, session state, message keys) must never be logged; persistence helpers write files atomically.
- WSS relies on Blood's pre-alpha `pkg/http`/`pkg/tls` WebSocket and TLS 1.3 implementations; they are unaudited and must not be treated as production-grade. 2FA/SRP-6a helpers are implemented and tested but remain cryptographically unaudited.
## Concurrent upload design

`src/parallel_upload.blood` provides an opt-in blocking concurrent helper over `std.tasks.run_workers`. Workers are bounded by the caller-provided `RpcWorkerSpec` list (one independent connection/session each, unique session ids enforced); no linear `Client` is shared and input bytes are read-only. Parts are statically assigned round-robin and every part is sent at most once. The result is aggregated deterministically in worker/part order (lowest failing part wins), with structured `ParallelUploadOutcome`/`ParallelPartError` values so failures do not require exceptions. On single-threaded task layers workers execute inline and produce the same outcome.

## Concurrent download design

`src/parallel_download.blood` mirrors the upload design (independent sessions, round-robin ranges, deterministic lowest-offset failure) with two download-specific rules. Concurrency is capped at PoolTasks width - 1: slot 0 belongs to the calling thread, which parks as supervisor while workers run, so width-many long-lived workers would never all start (the scheduler trap recorded in the Blood notes); `parallel_download_concurrency` makes the bound pure and testable. File-reference recovery is caller-fed rather than ambient: Blood closures do not capture, so the caller re-reads the source message/document and supplies `refreshed_location`; each worker switches once on `FILE_REFERENCE_EXPIRED` and retries its range, matching Telethon's recovery semantics without hidden state. CDN handling reuses `DownloadAssembler` redirect/decryption/hash verification; as in sequential `download_file`, CDN ranges run over the worker's existing connection instead of a dedicated CDN-DC session (recorded deviation; grammers has no CDN support and Telethon's CDN hash verification is dead code, while bloodmt verifies hashes before reporting success).
## Concurrent pooled invoke design

`src/invoke.blood` is the first slice of the async runtime, modelled on Telethon's sender loop and grammers' pooled invoke but in Blood idioms. One actor task (`run_invoke_actor`) owns a `Client`, so session sequencing has exactly one writer; callers submit bodies through a bounded channel (`InvokeHandle.submit`, fail-fast `QueueFull`/`Closed` with the body handed back) and receive a linear `ReplyHandle`, making exactly-one answer a type property. The actor drains queued requests into one `msg_container` (up to `InvokeConfig.max_batch`; `next_container_tracked` exposes inner msg_ids), correlates `rpc_result`/`rpc_error` by `req_msg_id` regardless of arrival order or container wrapping, resends a batch once after resendable `bad_msg_notification` codes (16/17/48), and resolves every pending reply as `Disconnected` when the transport drops. Non-RPC events are counted in `InvokeActorReport`, not delivered; updates routing remains the updates runtime's job. Typed RPC over the actor reuses the strict `decode_rpc_*` decoders via `ReplyHandle.wait_typed`/`InvokeOutcome.into_typed` with an `ActorTypedError` surface (actor-only `Disconnected`/`InvalidRequest` beside the shared `TypedRpcError`). Keepalive races the idle submit-queue wait against a ping deadline (`keepalive_interval_ms`); because the transport has no non-blocking read, the pong is correlated during the next batch read rather than blocking the queue. In-actor reconnect (`reconnect_addr` + `ReconnectPolicy`) resolves pending replies `Disconnected` and never replays them (they may already have been applied), then serves the next batch on the new connection — the same safe/unsafe split as blocking `rpc_reconnecting`. `invoke_pooled` distributes bodies round-robin over independent connections, capping long-lived workers at `pool_width(width, requested)` = `width - 1`: one PoolTasks slot belongs to the waiting owner, and `width` long-lived workers plus a parked supervisor would never all start. The blocking `Client.rpc` remains as the simple path (inverse of Telethon's sync wrapper over async).

## Live test-DC probe safety

`bloodmt.live.parse_live_config` requires the literal flag `"1"` before any network work; all other values return `Disabled`. Configuration is pure and field-validated. `probe_live_test_dc` only performs the unauthenticated auth-key handshake and `help.getConfig`, handles one salt retry, and returns structured results; deterministic timestamp-derived nonces mean the probe key is for test diagnostics only, never production accounts. `examples/live_test_dc.blood` defaults to an offline disabled notice.

## Entity cache design

`src/peer.blood` (`bloodmt.peer`) follows Telethon/grammers entity addressing as a design reference, with Blood-idiomatic deviations: the cache is explicit caller-owned state (no ambient client field or shared mutability), filling goes through one pure funnel (`extend`/`extend_from_updates`/`extend_from_resolved`) instead of auto-caching inside every RPC, and freshness is an explicit choice (`resolve_username_cached` vs `resolve_username_fresh`) rather than two differently-named lookup methods. Indexes use `std.SecureMap` because ids/usernames are server-controlled (HashDoS); eviction is bounded LRU with self and pinned (update-state) channels exempt, matching Telethon flush semantics without a session database. Persistence reuses the session binary style and can bundle the unchanged session-state bytes, instead of a SQLite entity table.
