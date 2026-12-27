# bloodmt design

- API layer pinned to 237 from telegramdesktop/tdesktop commit 0828b3c12.
- Generated TL code lives in `src/generated/` and is reproducible from `schema/api.tl` and `schema/mtproto.tl`.
- Crypto uses std.crypto primitives where complete and validated; missing modes (AES-IGE/CTR, RSA, SRP) are implemented in Blood with published test vectors.
- All auth/session state is explicit; secrets are wiped where feasible and never logged.
