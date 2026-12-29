# Schema provenance

Pinned Telegram API TL schemes from `telegramdesktop/tdesktop`:

- Commit: `0828b3c121778001ff9402e18473d1d5f9d8d20d` ("Update API scheme to layer 237.")
- `api.tl`: `Telegram/SourceFiles/mtproto/scheme/api.tl` (312224 bytes, 3430 lines)
- `mtproto.tl`: `Telegram/SourceFiles/mtproto/scheme/mtproto.tl` (5663 bytes, 128 lines)
- Source URL pattern: `https://raw.githubusercontent.com/telegramdesktop/tdesktop/<commit>/Telegram/SourceFiles/mtproto/scheme/<file>`
- Fetched: 2026-12-27

Regenerate generated TL code after updating these files, from the repository
root (`tools/tl_gen.blood` is the parser library, not an entrypoint):

```sh
blood build bloodmt.tlgen.codegen.main -o .tlgen.exe && ./.tlgen.exe && rm .tlgen.exe
blood build bloodmt.tlgen.codegenapi.main -o .tlgenapi.exe && ./.tlgenapi.exe && rm .tlgenapi.exe
```
