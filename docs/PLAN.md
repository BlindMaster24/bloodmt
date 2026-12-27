# bloodmt roadmap

Status legend: [x] done, [~] in progress, [ ] pending. Pinned TL schema: layer 237 (tdesktop 0828b3c1).

## Phase 1 — TL schema and generator
- [x] 1.1 Workspace scaffold, CI, cache prune, schema provenance.
- [x] 1.2 Blood TL parser: combinator lines, ids, flags, bare types, vectors, generics; 100% of api.tl and mtproto.tl parsed or explicitly categorized.
- [x] 1.3 Generator emits core `mtproto.tl` structs, unions and binary codecs (flags, flags2, constructor ids, LE ints, vectors, strings, bytes); 4 tests.
- [x] 1.4 API subset generator with dependency closure (13 roots incl. auth.sendCode/signIn/logOut, users.getUsers/getFullUser, messages.sendMessage, updates.getState/getDifference, account.getPassword, help.getConfig/getNearestDc): 966 structs, 113 unions, 47k lines compiled; 5 tests; full known-constructors coverage pending.

## Phase 2 — crypto
- [x] 2.1 AES-256 ECB, IGE and CTR in `src/crypto/aes.blood`; NIST ECB and OpenSSL IGE/CTR vectors; 5 tests.
- [~] 2.2 BigInt, mod_pow, RSA PKCS#1 v1.5, Telegram RSA encryption/fingerprints, aux_hash/new_nonce_hash, DH derive_key_iv/validation, gcd/Miller-Rabin/Pollard rho; 14 tests; SRP-6a pending.
- [~] 2.3 MTProto 2.0 msg_key and AES key/IV derivation with encrypt/decrypt_payload (verified by reference vector); obfuscated2 init and other hashes pending.

## Phase 3 — transports
- [x] 3.1 Abridged, intermediate and full framing, CRC-32, DecodeStatus NeedMore/Invalid; 5 tests.
- [~] 3.2 TCP transport (abridged/intermediate/full, loopback tests) done; obfuscated2 and WSS via pkg/http pending.
- [ ] 3.3 Transport fault tests (partial frames, oversized frames, replay of header).

## Phase 4 — MTProto session and RPC
- [x] 4.1 Auth-key DH exchange, server/client nonce checks, secret derivation (auth/exchange.blood + auth/handshake.blood with offline simulated server handshake).
- [~] 4.2 Envelopes, containers, rpc_result/rpc_error, MsgsAck, msg_id/seq_no, session requests/reception, bad_server_salt update, containers, outgoing msgs_ack drain; 17 tests; future salts/resend pending.
- [~] 4.3 RPC request/result/error matching and server salt handling in session.blood; session pool, persistence and DC switch pending.
- [~] 4.4 UpdatesState pts/qts/seq/date pure helpers (check_pts/check_seq/advance); getDifference/getChannelDifference loop pending.

## Phase 4.5 — Updates state
- [~] 4.5 UpdatesState pts/qts/seq/date pure state helpers (check_pts, check_seq, advance_*); 3 tests; getDifference loop pending.

## Phase 5 — client API and release
- [ ] 5.1 Auth flows (QR/phone/code/2FA), send_code, sign_in, bot authorization.
- [ ] 5.2 Files upload/download, DC options, config, simple high-level client helpers.
- [ ] 5.3 Offline fake DC tests, opt-in live test DC tests, docs, examples, CHANGELOG, tag v0.1.0.
