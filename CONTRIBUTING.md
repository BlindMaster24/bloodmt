# Contributing to bloodmt

MTProto 2.0 client for the Blood programming language (pinned Blood 0.0.26, TL layer 238).

## Setup
Install Blood 0.0.26. In non-interactive shells set `BLOOD_TOOLCHAIN_AUTO=1`.
See `AGENTS.md` for layout and `docs/GETTING_STARTED.md` to run examples.

## Gate before every push
Run on the exact tree being pushed, sequentially under load (`BLOOD_JOBS=1`):
`blood check`, `blood test`, `blood lint --format=compact`, and build the hello example
(`blood build bloodmt.examples.hello.main -o .tmp_build.exe`, then delete the binary).
Never push unverified work relying on CI. If the gate cannot complete (OOM/load), wait and retry.

## Changes
- Small commits, one batch per commit. Regression test for every bug fix.
- Generated TL codecs in `src/generated/` are never edited by hand; regenerate via `tools/`.
- Update `CHANGELOG.md`, `docs/DEVLOG.md` and affected docs in the same commit; one truth for test counts/status.
- English for code, comments, docs and test titles. Zero `std.Unsafe`; explicit `needs`/`fails`.
- Telethon/grammers are design references only; record deviations in `docs/DESIGN.md`.
- Never commit secrets, session files or build outputs.
