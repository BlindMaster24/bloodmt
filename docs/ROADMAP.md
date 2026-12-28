# bloodmt roadmap

## 1.0.0 — released 2026-12-28

Stable public API for the core MTProto 2.0 layer and high-level blocking clients:

- TL parser/generator (flags/flags2, core mtproto + API subset closure, codecs; pinned layer 237) and deterministic regeneration tools.
- Crypto: AES-256 ECB/IGE/CTR (cold one-shot + continuous CtrStream), MTProto 2.0 SHA-256 KDF, AES-IGE encrypt/decrypt, RSA PKCS#1 v1.5 + fingerprint, BigInt mod_pow/gcd/Miller-Rabin/Pollard rho/mod_inverse, constant-time compare.
- Auth: req_pq/DH handshake state machine + simulated server vectors, auth builders (sendCode/importBotAuthorization/signIn/signUp/resendCode/cancelCode/importAuthorization/logOut/exportAuthorization/resetAuthorizations).
- Transport: abridged, intermediate, full (CRC) framing; TcpTransport; Obfuscated2 header + CtrStream + ObfuscatedTransport (loopback tested); high-level bloodmt.Client (plain TCP) and ObfuscatedClient.
- Session: encrypted RPC requests/results/errors, containers, acks, bad_server_salt, bad_msg_notification, future_salts, new_session_created, ping/pong, time offset, binary persistence + files, SessionPool persistence, DC option tables.
- Updates: UpdatesState pts/qts/seq/date helpers + binary persistence, getState/getDifference request builders.
- Examples, CI pinned to Blood 0.0.25, 127 meaningful tests.

Policy: Semantic Versioning. 1.x releases add backward-compatible features or fixes; breaking changes require 2.0.0.

## Post-1.0 backlog (additive, 1.x)

- WSS transport and SRP-6a (2FA) flows.
- Expanded TL API closure (help.getConfig, auth.sendCode, auth.signIn added in 1.1 work); full API coverage, update difference loops, media upload/download remain.
- Opt-in live test-DC suite and fake-DC harness.
