# bloodmt roadmap

Status: active development on Blood 0.0.25; pinned TL layer 237 (tdesktop 0828b3c1). [x] done, [~] partial, [ ] pending.

## Done
- TL parser/generator (flags/flags2) core mtproto + API subset (966 structs, 113 unions) codecs.
- Crypto: AES-256 ECB/IGE/CTR, BigInt mod_pow/RSA/fingerprint/gcd/Miller-Rabin/Pollard rho/mod_inverse, MTProto 2.0 SHA-256 key/IV/msg_key/encrypt/decrypt, auth-key hashes/DH validation.
- Auth: req_pq/DH exchange/handshake + simulated server handshake; sendCode/importBotAuthorization/importAuthorization/logOut/exportAuthorization builders.
- Transport: abridged/intermediate/full framing + CRC, TcpTransport, loopback/fault tests.
- Session: encrypted RPC/result/error, containers + next_container, bad_server_salt, acks queue/drain, future_salts codec/selection/apply, time offset, persistence encode/decode/files, DC option tables, SessionPool keys.
- Updates: UpdatesState helpers + persistence, getState/getDifference builders.
- 100+ tests; CI pinned to Blood v0.0.25.

## Next
- [~] Obfuscated2 header/streams and ObfuscatedTransport (loopback test done); WSS pending.
- [ ] SRP-6a (2FA) and full auth/sign-in flows.
- [~] SessionPool binary persistence done, high-level bloodmt.Client plain RPC done; obfuscated/WSS client and DC migration pending.
- [ ] Updates getDifference/getChannelDifference loop integration.
- [ ] Offline fake DC, opt-in live tests, examples, release v0.1.0.
