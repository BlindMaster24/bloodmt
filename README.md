# bloodmt

Status: v1.0.0 (see CHANGELOG.md).

MTProto client framework for the Blood programming language, targeting Telegram API layer 237.

Work in progress toward `v0.1.0`. See [docs/PLAN.md](docs/PLAN.md).

## Layout
- `src/` library sources, `src/generated/` generated TL code, `schema/` pinned TL schemes, `tools/` generator, `tests/`, `docs/`, `examples/`.

## Quick start
```sh
blood check
blood test
blood lint
blood build bloodmt.examples.hello.main -o hello
./hello
```

## Inspiration
Inspired by Telethon. Implementation in idiomatic Blood with no `std.Unsafe`.

## License
MIT.
