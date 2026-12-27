# bloodmt agent guide

MTProto client framework for the Blood programming language, pinned to Telegram API layer 237. The root package is the `bloodmt` library, `examples/` is the runnable member, and `tools/` holds generators.

## Layout
- `src/` — hand-written library sources: `tl/`, `crypto/`, `transport/`, `mtproto/`, `updates/`, `auth/`, `client/`.
- `src/generated/` — generated TL types and functions (never edit by hand).
- `schema/` — pinned `api.tl`, `mtproto.tl` and `PROVENANCE.md`.
- `tools/` — TL parser and generator.
- `tests/`, `docs/`, `examples/`.

## Conventions
- No simplifications: implement the complete, correct design; never trade correctness, safety, or coverage for brevity. Defer only with an entry in `docs/PLAN.md`.
- Zero `std.Unsafe`; explicit `needs`/`fails`; pure transforms and IO at edges.
- Write `pub` on exported items and fields, `priv` on hidden ones.
- Write all source, docs and test titles in English.
- Small commits after green `blood check`, `blood test`, `blood lint`; keep `docs/DEVLOG.md`.
