# bloodmt agent guide

MTProto 2.0 client framework for the Blood programming language, pinned to Telegram API layer 237. The root package is the `bloodmt` library, `examples/` is the runnable member, and `tools/` holds generators.

## Layout
- `src/` — hand-written library sources: `tl/`, `crypto/`, `auth/`, `transport/`, `mtproto/`, `updates/` (runtime, MessageBox, socket wiring), `upload/`, domain builders (`messages/`, `channels/`, `contacts/`, `users/`, `account/`, `help/`), `test/` (FakeDc), plus high-level `client.blood`, `client_actions.blood`, `typed_rpc.blood`, `obfuscated_client.blood`, `wss_client.blood`, `parallel_upload.blood`, `parallel_download.blood`, `live_probe.blood` and `lib.blood`.
- `src/` — hand-written library sources: `tl/`, `crypto/`, `auth/`, `transport/`, `mtproto/`, `updates/`, `upload/`, domain builders (`messages/`, `channels/`, `contacts/`, `users/`, `account/`, `help/`), `test/` (FakeDc), plus high-level `peer.blood` (entity cache), `client.blood`, `client_actions.blood`, `typed_rpc.blood`, `obfuscated_client.blood`, `wss_client.blood`, `parallel_upload.blood`, `live_probe.blood` and `lib.blood`.
- `src/` — hand-written library sources: `tl/`, `crypto/`, `auth/`, `transport/`, `mtproto/`, `updates/`, `upload/`, domain builders (`messages/`, `channels/`, `contacts/`, `users/`, `account/`, `help/`), `session/` (pluggable session store), `test/` (FakeDc), plus high-level `client.blood`, `client_actions.blood`, `typed_rpc.blood`, `obfuscated_client.blood`, `wss_client.blood`, `parallel_upload.blood`, `live_probe.blood` and `lib.blood`.
- `src/` — hand-written library sources: `tl/`, `crypto/`, `auth/`, `transport/`, `mtproto/`, `updates/`, `upload/`, domain builders (`messages/`, `channels/`, `contacts/`, `users/`, `account/`, `help/`), `test/` (FakeDc), plus high-level `client.blood`, `client_actions.blood`, `friendly.blood`, `typed_rpc.blood`, `obfuscated_client.blood`, `wss_client.blood`, `parallel_upload.blood`, `live_probe.blood` and `lib.blood`.
- `src/` — hand-written library sources: `tl/`, `crypto/`, `auth/`, `transport/` (framing, TCP, obfuscated2, proxy, MTProxy, WSS), `mtproto/`, `updates/`, `upload/`, domain builders (`messages/`, `channels/`, `contacts/`, `users/`, `account/`, `help/`), `test/` (FakeDc), plus high-level `client.blood`, `client_actions.blood`, `typed_rpc.blood`, `obfuscated_client.blood`, `wss_client.blood`, `parallel_upload.blood`, `live_probe.blood` and `lib.blood`.
- `src/` — hand-written library sources: `tl/`, `crypto/`, `auth/`, `transport/`, `mtproto/`, `updates/`, `upload/`, domain builders (`messages/`, `channels/`, `contacts/`, `users/`, `account/`, `help/`), `test/` (FakeDc), plus high-level `client.blood`, `client_actions.blood`, `typed_rpc.blood`, `events.blood`, `obfuscated_client.blood`, `wss_client.blood`, `parallel_upload.blood`, `live_probe.blood` and `lib.blood`.
- `src/` — hand-written library sources: `tl/`, `crypto/`, `auth/`, `transport/` (framing, TCP, obfuscated2, proxy, MTProxy, WSS), `mtproto/`, `updates/`, `upload/`, `session/` (pluggable session store), domain builders (`messages/`, `channels/`, `contacts/`, `users/`, `account/`, `help/`), `test/` (FakeDc), plus high-level `peer.blood` (entity cache), `client.blood`, `client_actions.blood`, `friendly.blood`, `events.blood`, `invoke.blood`, `typed_rpc.blood`, `obfuscated_client.blood`, `wss_client.blood`, `parallel_upload.blood`, `parallel_download.blood`, `live_probe.blood` and `lib.blood`.
- `src/` — hand-written library sources: `tl/`, `crypto/`, `auth/`, `transport/` (framing, TCP, obfuscated2, proxy, MTProxy, WSS), `mtproto/`, `updates/` (incl. MessageBox), `upload/`, `session/` (pluggable session store), domain builders (`messages/`, `channels/`, `contacts/`, `users/`, `account/`, `help/`), `test/` (FakeDc), plus high-level `peer.blood` (entity cache), `client.blood`, `client_actions.blood`, `friendly.blood`, `invoke.blood` (pooled invoke actor), `events.blood`, `typed_rpc.blood`, `obfuscated_client.blood`, `wss_client.blood`, `parallel_upload.blood`, `parallel_download.blood`, `live_probe.blood` and `lib.blood`.
- `src/generated/` — generated TL codecs (`mtproto.blood`, `api.blood`); never edit by hand.
- `schema/` — pinned `api.tl`, `mtproto.tl` and `PROVENANCE.md`.
- `tools/` — TL parser (`tl_gen.blood`) and code generator (`tl_codegen.blood`) with entrypoints `tl_codegen_main.blood` (`bloodmt.tlgen.codegen.main`, core mtproto) and `tl_codegen_api_main.blood` (`bloodmt.tlgen.codegenapi.main`, API closure).
- `tests/` — deterministic unit, vector and loopback tests.
- `examples/` — runnable examples (`hello`, offline FakeDc `demo_flow`, offline `session_string`/`peer_cache`, opt-in `live_test_dc` probe and `live_multi_dc` suite, disabled by default).
- `docs/` — guide, getting started, cookbook, testing, design notes, roadmap, plan and development log.

## Workflow
- Inner loop: `blood test` (or a single file). Finish gate: `blood check`, `blood test`, `blood lint --format=compact`, then `blood build bloodmt.examples.hello.main -o .tmp_build.exe` and delete the binary.
- Regenerate codecs: `blood build bloodmt.tlgen.codegen.main -o .tlgen.exe`, run it, then `blood build bloodmt.tlgen.codegenapi.main -o .tlgenapi.exe` and run it; delete binaries.
- The compiler is pinned to `0.0.27` in `workspace.blood`. In non-interactive shells set `BLOOD_TOOLCHAIN_AUTO=1` so Blood can download the pinned toolchain without prompting.
- Do not commit build outputs; `.blood/`, `target/`, `outputs/` and built binaries are ignored.

## Conventions
- No simplifications: implement the complete, correct design; never trade correctness, safety or coverage for brevity. Defer only with an entry in `docs/PLAN.md`.
- Zero `std.Unsafe`; declare `needs`/`fails` explicitly; keep transforms pure and I/O at the edges.
- Write `pub` on exported items and fields, `priv` on hidden ones.
- Write all source, comments, docs and test titles in English.
- Small commits after green `blood check`, `blood test`, `blood lint`; keep `docs/DEVLOG.md` and `CHANGELOG.md` current.
- Telethon/grammers are design references only: follow Blood idioms and record intentional deviations in `docs/DESIGN.md`.
