# bloodmt

[![BloodPkg](https://bloodpkg.org/badge/blindmaster24/bloodmt.svg)](https://bloodpkg.org/pkg/blindmaster24/bloodmt/)

MTProto 2.0 client framework for the [Blood](https://github.com/anomalyco/blood) programming language, pinned to Telegram API layer **238** and built on **Blood 0.0.26**.

`bloodmt` provides deterministic Telegram TL codecs, MTProto cryptography, authentication handshakes, TCP transports (including obfuscated2, SOCKS5/HTTP CONNECT proxies and MTProxy), an encrypted session layer, updates state persistence and high-level blocking clients.

## Status

`v1.1.0` latest release — stable core, **128 tests** at release; current `main` adds SRP-6a/2FA helpers, login-token and password-recovery auth helpers, updates difference loops, channel difference support, upload/download helpers, download assembly/CDN helpers including CDN fetch/reupload client helpers, WSS transport over `pkg/http` and a deterministic fake-DC harness with **264 tests** passing on Blood `0.0.26`, pinned TL layer `238` (tdesktop `0828b3c1` + TDLib `48b4c4b` delta).
`v1.1.0` latest release — stable core, **128 tests** at release; current `main` adds SRP-6a/2FA helpers, login-token and password-recovery auth helpers, updates difference loops, channel difference support, upload/download helpers, download assembly/CDN helpers including CDN fetch/reupload client helpers, WSS transport over `pkg/http` and a deterministic fake-DC harness with **267 tests** passing on Blood `0.0.26`, pinned TL layer `238` (tdesktop `0828b3c1` + TDLib `48b4c4b` delta).
`v1.1.0` latest release — stable core, **128 tests** at release; current `main` adds SRP-6a/2FA helpers, login-token and password-recovery auth helpers, updates difference loops, channel difference support, upload/download helpers, download assembly/CDN helpers including CDN fetch/reupload client helpers, WSS transport over `pkg/http` and a deterministic fake-DC harness with **263 tests** passing on Blood `0.0.26`, pinned TL layer `238` (tdesktop `0828b3c1` + TDLib `48b4c4b` delta).
`v1.1.0` latest release — stable core, **128 tests** at release; current `main` adds SRP-6a/2FA helpers, login-token and password-recovery auth helpers, updates difference loops, channel difference support, upload/download helpers, download assembly/CDN helpers including CDN fetch/reupload client helpers, WSS transport over `pkg/http` and a deterministic fake-DC harness with **262 tests** passing on Blood `0.0.26`, pinned TL layer `238` (tdesktop `0828b3c1` + TDLib `48b4c4b` delta).
`v1.1.0` latest release — stable core, **128 tests** at release; current `main` adds SRP-6a/2FA helpers, login-token and password-recovery auth helpers, updates difference loops, channel difference support, upload/download helpers, download assembly/CDN helpers including CDN fetch/reupload client helpers, WSS transport over `pkg/http` and a deterministic fake-DC harness with **265 tests** passing on Blood `0.0.26`, pinned TL layer `238` (tdesktop `0828b3c1` + TDLib `48b4c4b` delta).
`v1.1.0` latest release — stable core, **128 tests** at release; current `main` adds SRP-6a/2FA helpers, login-token and password-recovery auth helpers, updates difference loops, channel difference support, upload/download helpers, download assembly/CDN helpers including CDN fetch/reupload client helpers, WSS transport over `pkg/http` and a deterministic fake-DC harness with **262 tests** passing on Blood `0.0.26`, pinned TL layer `238` (tdesktop `0828b3c1` + TDLib `48b4c4b` delta).
`v1.1.0` latest release — stable core, **128 tests** at release; current `main` adds SRP-6a/2FA helpers, login-token and password-recovery auth helpers, updates difference loops, channel difference support, upload/download helpers, download assembly/CDN helpers including CDN fetch/reupload client helpers, WSS transport over `pkg/http` and a deterministic fake-DC harness with **271 tests** passing on Blood `0.0.26`, pinned TL layer `238` (tdesktop `0828b3c1` + TDLib `48b4c4b` delta).
`v1.1.0` latest release — stable core, **128 tests** at release; current `main` adds SRP-6a/2FA helpers, login-token and password-recovery auth helpers, updates difference loops, channel difference support, upload/download helpers, download assembly/CDN helpers including CDN fetch/reupload client helpers, WSS transport over `pkg/http` and a deterministic fake-DC harness with **265 tests** passing on Blood `0.0.26`, pinned TL layer `238` (tdesktop `0828b3c1` + TDLib `48b4c4b` delta).
`v1.1.0` latest release — stable core, **128 tests** at release; current `main` adds SRP-6a/2FA helpers, login-token and password-recovery auth helpers, updates difference loops, channel difference support, upload/download helpers, download assembly/CDN helpers including CDN fetch/reupload client helpers, WSS transport over `pkg/http` and a deterministic fake-DC harness with **266 tests** passing on Blood `0.0.26`, pinned TL layer `238` (tdesktop `0828b3c1` + TDLib `48b4c4b` delta).
`v1.1.0` latest release — stable core, **128 tests** at release; current `main` adds SRP-6a/2FA helpers, login-token and password-recovery auth helpers, updates difference loops, channel difference support, upload/download helpers, download assembly/CDN helpers including CDN fetch/reupload client helpers, WSS transport over `pkg/http` and a deterministic fake-DC harness with **260 tests** passing on Blood `0.0.26`, pinned TL layer `238` (tdesktop `0828b3c1` + TDLib `48b4c4b` delta).
`v1.1.0` latest release — stable core, **128 tests** at release; current `main` adds SRP-6a/2FA helpers, login-token and password-recovery auth helpers, updates difference loops, channel difference support, upload/download helpers, download assembly/CDN helpers including CDN fetch/reupload client helpers, WSS transport over `pkg/http` and a deterministic fake-DC harness with **269 tests** passing on Blood `0.0.26`, pinned TL layer `238` (tdesktop `0828b3c1` + TDLib `48b4c4b` delta).

The crypto and network layers are implemented from published specifications and test vectors, but the Blood cryptography/network stack is pre-alpha and unaudited. Review [SECURITY.md](SECURITY.md) before using real accounts.

## Features

### TL layer and generator
- Pinned `schema/api.tl` and `schema/mtproto.tl` with provenance.
- Deterministic Blood TL parser/generator (`tools/tl_codegen.blood`) supporting flags, flags2, vectors and bare/boxed constructors.
- Generated codecs for the core MTProto layer and API closure: 1,329 structs and 152 unions/enums under `src/generated/`.

### Cryptography
- AES-256 ECB block ops, IGE encrypt/decrypt and CTR mode with one-shot helpers, offset-addressed `ctr_crypt_at` and a continuous `CtrStream`.
- MTProto 2.0: message key, AES key/IV derivation from auth key, payload encrypt/decrypt and auth-key id.
- RSA PKCS#1 v1.5 encryption, Telegram padded variant and key fingerprint.
- BigInt helpers: modular exponentiation, GCD, Miller-Rabin, Pollard rho factoring, modular inverse, big-endian conversions.
- Constant-time equality helper.
- SRP-6a (2FA): PH1/PH2 password derivation, safe-prime/generator validation, verifier and client proof (`A`/`M1`) helpers.

### Authentication
- `req_pq_multi` / DH handshake state machine (`handshake_start`, `handshake_step`, `perform_handshake`) with simulated server vectors.
- DH exchange helpers (`build_pq_inner_data`, `decrypt_server_dh_answer`, `build_client_dh_encrypted`, `verify_dh_gen`).
- Auth request builders: `get_password`, `send_code`, `sign_in`, `sign_up`, `resend_code`, `cancel_code`, `import_bot_authorization`, `import_authorization`, `export_authorization`, `log_out`, `reset_authorizations`, `check_password`, `export_login_token`, `import_login_token`, `accept_login_token`, `request_password_recovery`, `recover_password`, `check_recovery_password`.
- Auth response decoders: `decode_login_token` (`auth.LoginToken` token/migrate/success) and `decode_password_recovery` (`auth.PasswordRecovery`), strict trailing-byte rejection.
- 2FA password helpers: `parse_account_password`, `password_verifier`, `check_password_request`; server-side SRP helpers `srp_compute_b`, `srp_server_expected_m1`, `srp_server_verify`.
- Blocking login/auth flow orchestration (`bloodmt.auth.request_code`, `sign_in_with_code`, `check_password_login`, `login_with_code`) with typed `AuthOutcome`/`AuthError`/`AuthStage` states, SentCode channel/payment/authorization classification and automatic 2FA SRP handling.
- Additional typed request builders in `bloodmt.messages` (`send_message`, `send_media`, `forward_messages`, `search`, `get_peer_dialogs`, `set_typing`, `edit_message`, `delete_messages`, `get_history`, `get_dialogs`, `get_messages`, `read_history`, `get_chats`, `get_full_chat`, `get_common_chats`, `get_unread_mentions`, `get_pinned_dialogs`, `get_peer_settings`, `upload_media`, `save_draft`, `get_all_drafts`, `clear_all_drafts`, `get_message_edit_data`, `get_scheduled_history`, `get_scheduled_messages`, `send_scheduled_messages`, `delete_scheduled_messages`, `search_global`, `get_search_counters`, `get_document_by_hash`, `send_multi_media`, `send_reaction`, `get_messages_views`, `get_message_reactions_list`, `read_message_contents`, `read_mentions`, `get_replies`, `get_discussion_message`, `update_pinned_message`, `unpin_all_messages`, `delete_history`), `bloodmt.contacts` (`get_contacts`, `resolve_username`, `get_blocked`, `search`, `delete_contacts`, `get_statuses`, `block`, `unblock`), `bloodmt.channels` (`get_channels`, `join_channel`, `leave_channel`, `create_channel`, `invite_to_channel`, `get_participants`, `edit_title`, `get_full_channel`, `delete_channel`, `edit_photo`, `edit_admin`, `edit_banned`, `get_admin_log`, `set_discussion_group`, `get_admined_public_channels`, `get_messages`, `read_history`, `get_participant`, `check_username`, `update_username`, `export_message_link`, `delete_history`, `toggle_slow_mode`), `bloodmt.users` (`get_full_user`, `get_full_user_by_id`, `get_users`), `bloodmt.account` (`update_profile`, `update_status`, `update_username`, `get_password_settings`, `get_authorizations`, `reset_authorization`, `get_web_authorizations`, `reset_web_authorization`, `get_notify_settings`, `update_notify_settings`) and `bloodmt.help` (`get_app_config`, `get_nearest_dc`, `get_config`, `get_cdn_config`, `get_support`, `get_terms_of_service_update`, `get_app_update`), with generated codecs for their responses.

### Transports
- Framing for abridged, intermediate and full (CRC32) MTProto transports with incremental `FrameStream`.
- Blocking `TcpTransport` over `std.sys.Net`.
- Obfuscated2 header bootstrap with continuous AES-CTR streams and `ObfuscatedTransport`.
- WSS transport (`WssTransport`, `WssClient`) over `pkg/http` `WsConn` with raw binary WebSocket messages, TLS 1.3 via `wss://`, fail-closed insecure/private-address defaults and configurable frame/timeouts.
- Upload/download helpers: part splitting/joining, sequential `UploadPlan`, aligned `download_ranges`, `DownloadAssembler` (out-of-order chunk assembly, bounds/overlap validation, CDN redirect metadata and AES-CTR CDN chunk decryption), `upload.saveFilePart`/`saveBigFilePart`/`getFile` builders, `upload.File` decoding, CDN `getCdnFile`/`reuploadCdnFile`/`getFileHashes`/`getCdnFileHashes` builders/decoders, SHA-256 `file_hashes` verification (`verify_file_hash`/`verify_file_hashes`/`DownloadAssembler.check_cdn_hashes`) and blocking client helpers `fetch_file_once`/`fetch_cdn_file_once`/`reupload_cdn_file_once`, plus high-level blocking orchestration `upload_file`/`upload_plan_file` (small vs big part selection, Bool validation) and `download_file` (ranges, CDN redirect/reupload retry, chunk decryption and hash verification) with typed outcomes.

### Session and MTProto messages
- Encrypted RPC requests/decoding, RPC results and errors, containers (`encode_container`, `next_container`), acknowledgements (`msgs_ack`), bad server salt, bad message notifications, future salts, time-offset adjustment.
- Ping/pong, `new_session_created` events and server packet encoding for fake servers/tests.
- Binary persistence for sessions, `SessionPool` (with file helpers) and production/test DC option tables; `DcEndpoint` and `DcPool` map pooled auth keys to IPv4/IPv6 endpoints for blocking multi-DC connects and pooled reconnects; `ReconnectPolicy` provides deterministic validated backoff schedules.

### Updates and clients
- `UpdatesState` helpers (`check_pts`, `advance_pts`, `check_seq`, `advance_seq`, `advance_date`) with binary and file persistence.
- `getState` / `getDifference` request builders and difference decoding/loop helpers: `apply_difference`, `fetch_difference_once`, `run_difference_loop`.
- Channel difference support: `get_channel_difference` builder and `apply_channel_difference` for empty/TooLong/difference responses.
- Blocking updates runtime: `run_updates`/`run_channel_difference` with `ProcessedUpdate` events, per-channel pts state persistence and stale/duplicate protection (`UpdatesRuntime`).
- Opt-in live test-DC probe (`bloodmt.live.parse_live_config`/`probe_live_test_dc`, disabled unless `BLOODMT_LIVE_TEST_DC=1` with explicit endpoint/key env configuration; example `examples/live_test_dc.blood`).
- Optional concurrent multi-part upload `parallel_upload_file` and multi-range download `parallel_download_file` over `std.tasks` with one independent `Client`/session per worker (`RpcWorkerSpec`), deterministic outcome aggregation and structured failure reporting; download concurrency respects PoolTasks width - 1, follows CDN redirects with final hash verification, and recovers from `FILE_REFERENCE_EXPIRED` when given a refreshed location.
- Opt-in live test-DC probe and multi-DC live suite (`bloodmt.live.parse_live_config`/`probe_live_test_dc`, `parse_live_suite_config`/`run_live_suite`/`format_suite_report`; disabled unless `BLOODMT_LIVE_TEST_DC=1` / `BLOODMT_LIVE_MULTI_DC=1` with explicit endpoint/key env configuration; examples `examples/live_test_dc.blood`, `examples/live_multi_dc.blood`).
- Optional concurrent multi-part upload `parallel_upload_file` over `std.tasks` with one independent `Client`/session per worker (`RpcWorkerSpec`), deterministic outcome aggregation and structured failure reporting.
- Expanded closure batch 2: channels full/delete/edit photo/admin/banned/admin-log/discussion/admined-public, account authorizations/web-authorizations/notify-settings, contacts statuses/block/unblock and help.getAppConfig builders + typed RPC/decoders.
- High-level blocking ergonomics on `Client`: `send_text_message`, `send_media_message`, `edit_message_text`, `delete_messages_by_id`, `resolve_username_info`, `fetch_contacts`, `join_channel_action`, `leave_channel_action`, `fetch_channel_participants`, plus `HistoryPaginator`/`DialogPaginator` cursor helpers and friendly `MessageIter`/`DialogIter` item iterators (`client.get_messages`/`client.iter_dialogs`, limit-aware, collect-with-total) with `send_message`/`forward_messages`/`read_history`/`set_typing`/`fetch_messages_by_id` wrappers.
- High-level blocking `bloodmt.Client` (plain TCP), `bloodmt.ObfuscatedClient` and `bloodmt.WssClient` with `connect`, `send_body`, `receive_events` and `close`; `Client` and `WssClient` also expose `rpc` (ObfuscatedClient does not).
- Optional concurrent multi-part upload `parallel_upload_file` over `std.tasks` with one independent `Client`/session per worker (`RpcWorkerSpec`), deterministic outcome aggregation, structured failure reporting and opt-in per-part retry of transport-lost parts (`retries`).
- Expanded closure batch 2: channels full/delete/edit photo/admin/banned/admin-log/discussion/admined-public, account authorizations/web-authorizations/notify-settings, contacts statuses/block/unblock and help.getAppConfig builders + typed RPC/decoders.
- High-level blocking ergonomics on `Client`: `send_text_message`, `send_media_message`, `edit_message_text`, `delete_messages_by_id`, `resolve_username_info`, `fetch_contacts`, `join_channel_action`, `leave_channel_action`, `fetch_channel_participants`, plus `HistoryPaginator` and `DialogPaginator` cursor helpers.
- High-level blocking `bloodmt.Client` (plain TCP), `bloodmt.ObfuscatedClient` and `bloodmt.WssClient` with `connect`, `send_body`, `receive_events`, `rpc`, `rpc_typed` and `close`. `rpc_typed(timestamp_ns, body, decode)` strictly decodes the result with any `decode_rpc_*` decoder on every transport; the named `rpc_*` helpers remain on `Client`.
- Deterministic fake-DC test harness (`bloodmt.test.FakeDc`) plus loopback integration flows for update differences, channel differences and media upload requests.

### Tooling and CI
- CI pinned to Blood `0.0.26`: package fetch and frozen lock check, `blood check`, `blood test`, `blood lint`, smoke example build and cache pruning. Documentation-only changes (`**/*.md`, `docs/**`, `LICENSE`, `blood-resource.json`, `.gitignore`) skip CI via `paths-ignore`.

## Requirements

- Blood `0.0.26` for current `main` (pinned in `workspace.blood`; set `BLOOD_TOOLCHAIN_AUTO=1` in non-interactive shells). The `v1.1.0` release was built on Blood `0.0.25`.
- `pkg/http` (WSS) and `pkg/bsqlite` (SQLite session store) pinned in `package.lock` (with `tls`/`tls.io` transitive deps and capability grants in `workspace.blood`); run `blood pkg fetch` offline/cache or with network for a fresh checkout
- Clang 16+ for native binaries

## Install

```sh
blood pkg add github:BlindMaster24/bloodmt@v1.1.0
```

Current `main` (unreleased) adds the WSS transport on `pkg/http` and the
SQLite session store on `pkg/bsqlite`, so a package consuming `main` — or a
future release containing them — must grant the transitive `http` and
`bsqlite` capability sets. Add the grants to your `workspace.blood`
(or standalone `package.blood`) first, then add the dependency with the
matching `--caps` flags (`blood pkg add` prints any missing flags and grants):

```blood
grants: [
    Grant { via: ["bloodmt", "http", "schedule"], caps: [.Clock] },
    Grant { via: ["bloodmt", "http", "tls"], caps: [.Fs] },
    Grant { via: ["bloodmt", "http", "tls.io"], caps: [.Fs, .Net] },
    Grant { via: ["bloodmt", "bsqlite"], caps: [.Clock, .Fs, .Stdio] },
]
```

```sh
blood pkg add github:BlindMaster24/bloodmt --branch main --caps .Clock --caps .Fs --caps .Net --caps .Process --caps .Random --caps .Scheduler --caps .Stdio
```

## Quick start

```sh
blood check
blood test
blood lint
blood build bloodmt.examples.hello.main -o hello
./hello
```

Expected output:

```text
hello from bloodmt (MTProto layer 238)
```

A minimal TL codec roundtrip:

```blood
let w = bloodmt.tl.Writer.new()
w.write_u32(0x7abe77ecu32)
w.write_i64(42i64)
let r = bloodmt.tl.Reader.new(w.buf)
let ctor = r.read_u32()?
let value = r.read_i64()?
```

## Examples

| Example | Demonstrates |
|---|---|
| `hello` | Smoke program that prints the pinned TL layer and tests `bloodmt.tl_layer()` |
| `demo_flow` | Offline end-to-end FakeDc flow: resolve username, send message, paginate history |
| `live_test_dc` | Opt-in live test-DC probe; prints a disabled notice and stays offline unless `BLOODMT_LIVE_TEST_DC=1` and endpoint/key env vars are set |
| `live_multi_dc` | Opt-in multi-DC live suite; probes each DC in `BLOODMT_LIVE_DCS` unauthenticated, prints per-DC results and a summary, exits non-zero unless all pass; stays offline unless `BLOODMT_LIVE_MULTI_DC=1` |

## Repository layout

| Path | Description |
|---|---|
| `src/tl/` | TL `Reader`/`Writer` and scalar codec helpers |
| `src/generated/` | Generated TL codecs (`api.blood`, `mtproto.blood`) — never edit by hand |
| `src/crypto/` | AES modes, MTProto 2.0 crypto, RSA, BigInt math, constant-time helpers |
| `src/transport/` | Framing, `TcpTransport`, obfuscated2, SOCKS5/HTTP proxy and MTProxy transports |
| `src/mtproto/` | Session, envelopes, containers, salts, msg ids, errors, DC options, pool, persistence |
| `src/auth/` | DH handshake, exchange helpers, auth request builders, login flow orchestration |
| `src/updates/` | Updates state, persistence, difference builders and blocking updates runtime |
| `src/messages/`, `src/channels/`, `src/contacts/`, `src/users/`, `src/account/`, `src/help/` | Typed TL request builders per API domain |
| `src/upload/` | Upload/download planning, CDN assembly and blocking transfer orchestration |
| `src/client.blood`, `src/obfuscated_client.blood`, `src/wss_client.blood` | High-level blocking clients |
| `src/client_actions.blood`, `src/typed_rpc.blood` | Pagination/action helpers and typed RPC over `Client` |
| `src/parallel_upload.blood`, `src/parallel_download.blood`, `src/live_probe.blood` | Concurrent multi-part upload/download; opt-in live test-DC probe |
| `src/parallel_upload.blood`, `src/live_probe.blood` | Concurrent multi-part upload; opt-in live test-DC probe and multi-DC live suite |
| `src/client_actions.blood`, `src/typed_rpc.blood` | Pagination/action helpers and typed RPC over all three clients |
| `src/parallel_upload.blood`, `src/live_probe.blood` | Concurrent multi-part upload; opt-in live test-DC probe |
| `src/transport/wss.blood` | WebSocket/WSS transport over `pkg/http` |
| `src/test/` | Deterministic fake-DC harness for loopback integration tests |
| `schema/` | Pinned `api.tl`, `mtproto.tl` and provenance |
| `tools/` | TL parser and code generators |
| `tests/` | Deterministic unit and loopback integration tests |
| `docs/` | Guides, design, roadmap, plan, testing notes and development log |

## Documentation

| Document | Contents |
|---|---|
| [docs/GETTING_STARTED.md](docs/GETTING_STARTED.md) | Toolchain setup, build, code layout and first steps |
| [docs/GUIDE.md](docs/GUIDE.md) | Complete API guide: TL, crypto, transports, auth, session, updates, clients |
| [docs/COOKBOOK.md](docs/COOKBOOK.md) | Recipes for TL encoding, RPC, persistence, crypto vectors and auth builders |
| [docs/TESTING.md](docs/TESTING.md) | Deterministic tests, loopback integration, vectors and CI gates |
| [docs/DESIGN.md](docs/DESIGN.md) | Architecture, protocol boundaries and security design |
| [docs/ROADMAP.md](docs/ROADMAP.md) | Released scope, versioning policy and post-1.1 backlog |
| [docs/PLAN.md](docs/PLAN.md) | Current development status and checklist |
| [docs/DEVLOG.md](docs/DEVLOG.md) | Chronological development log |
| [CHANGELOG.md](CHANGELOG.md) | Release notes in Keep a Changelog format |
| [SECURITY.md](SECURITY.md) | Security policy and cryptographic caveats |

## Development

Regenerate code from the pinned schemas:

```sh
# Core MTProto layer codecs -> src/generated/mtproto.blood
blood build bloodmt.tlgen.codegen.main -o .tlgen.exe
./.tlgen.exe
rm .tlgen.exe

# API subset codecs -> src/generated/api.blood
blood build bloodmt.tlgen.codegenapi.main -o .tlgenapi.exe
./.tlgenapi.exe
rm .tlgenapi.exe
```

Generation is deterministic from `schema/api.tl` and `schema/mtproto.tl`.

## Inspiration and design

Inspired by [Telethon](https://github.com/LonamiWebs/Telethon) and [Grammers](https://github.com/LonamiWebs/grammers). The implementation is idiomatic Blood with explicit `needs`/`fails`, explicit state and no `std.Unsafe`. Design decisions are recorded in [docs/DESIGN.md](docs/DESIGN.md).

## License

MIT — see [LICENSE](LICENSE).