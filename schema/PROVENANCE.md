# Schema provenance

Pinned Telegram API TL schemes from `telegramdesktop/tdesktop`:

- Base commit: `0828b3c121778001ff9402e18473d1d5f9d8d20d` ("Update API scheme to layer 237.")
- Layer 238 delta from TDLib `48b4c4b1aaa24244f6a1795a39c9d33c2e73b06b` ("Update layer to 238.", `td/generate/scheme/telegram_api.tl`): `updateChannelTooLong#97926e24` gains `last_message:flags.2?Message`; `walletStakingInfo#d90a0d4a` gains `daily_profit`/`monthly_profit`/`earned_total`. tdesktop-only SIM-bind constructors and `authorization.sim_bind_primary` retained (absent in TDLib 238). tdesktop had no layer-238 commit at fetch time.
- `api.tl`: `Telegram/SourceFiles/mtproto/scheme/api.tl` (312224 bytes, 3430 lines)
- `mtproto.tl`: `Telegram/SourceFiles/mtproto/scheme/mtproto.tl` (5663 bytes, 128 lines)
- Source URL pattern: `https://raw.githubusercontent.com/telegramdesktop/tdesktop/<commit>/Telegram/SourceFiles/mtproto/scheme/<file>`
- Fetched: 2026-12-27; layer-238 delta fetched 2026-12-29

Regenerate generated TL code after updating these files, from the repository
root (`tools/tl_gen.blood` is the parser library, not an entrypoint):

```sh
blood build bloodmt.tlgen.codegen.main -o .tlgen.exe && ./.tlgen.exe && rm .tlgen.exe
blood build bloodmt.tlgen.codegenapi.main -o .tlgenapi.exe && ./.tlgenapi.exe && rm .tlgenapi.exe
```
