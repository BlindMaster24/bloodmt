# bloodmt versioning roadmap (target 1.0)

Policy: Semantic Versioning; pre-1.0 breaking changes require CHANGELOG migration notes; 1.0.0 freezes the public API.

Current surface: pre-release (no tag yet), ~3450 public fn declarations (TL codecs + crypto/transport/session helpers), 100+ meaningful tests.

| Version | Theme | Scope | Exit criteria |
| --- | --- | --- | --- |
| 0.1.0 | MTProto foundation | TL generator, crypto (AES/IGE/CTR/RSA/BigInt/KDF), auth handshake + builders, transports abridged/intermediate/full/obfuscated2, session RPC/acks/containers/persistence, updates state, tests | CHANGELOG/examples/docs; green CI; tag v0.1.0 |
| 0.2.0 | Transports & auth | WSS transport, SRP-6a (2FA), full auth/sign-in flows, session pool persistence/DC migration, +30 tests | >=150 tests; docs |
| 0.3.0 | API & updates | Full TL API generation strategy, getDifference/getChannelDifference loops, media upload/download, flood_wait handling, +40 tests | >=190 tests |
| 0.4.0 | Integration | Offline fake DC, opt-in live tests against test DC, high-level client helpers, examples/bench, +30 tests | >=220 tests; docs complete |
| 1.0.0 | API freeze | Protocol completeness for supported layer, public API audit, fuzz/security review, docs, CI matrix | No roadmap blocker; >=250 tests; release approved |

Release gate for every tag: blood check/test/lint clean, examples build, CI green, CHANGELOG + DEVLOG updated, tag/release published.
