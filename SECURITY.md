# Security Policy

## Supported versions

The latest release is `1.1.0` (built on Blood `0.0.25`); current `main` is unreleased, targets Blood `0.0.26`, and pins TL layer 238. Security fixes are applied to the latest release line and the `main` branch.

## Reporting a vulnerability

Please report security issues privately through GitHub Security Advisories:

https://github.com/BlindMaster24/bloodmt/security/advisories/new

Do not open a public issue for a vulnerability. Include the affected version or commit, a minimal reproduction, and the impact you observed.

## Scope and caveats

- Cryptographic primitives (AES-256 modes, RSA PKCS#1 v1.5, MTProto 2.0 KDF, BigInt operations) and network transports are implemented in Blood on top of Blood's pre-alpha, unaudited standard library. Treat them as research-grade until independently reviewed.
- Auth keys, session state, message keys, passwords, API hashes and session identifiers are secrets. Never log them or commit real credentials; tests must use deterministic fake keys.
- Session and pool file helpers write atomically, but callers are responsible for filesystem permissions and secure storage of auth keys.
- SRP-6a/2FA helpers and the WSS transport are implemented on `main` (unreleased) and covered by deterministic tests, but neither has been independently reviewed; treat 2FA and WSS paths as unaudited and do not rely on them for production accounts yet.
- Crypto audit slice (2026-12-29, internal, not an independent review): AES-256 ECB/IGE/CTR, MTProto 2.0 msg_key/KDF, RSA (PKCS#1 v1.5 and Telegram scheme), SRP-6a and DH parameter validation checked against NIST/OpenSSL-style vectors, independent SRP vectors and Telethon/grammers reference behavior. Fixed: server-direction msg_key used the client auth_key slice, DH handshake accepted non-safe-prime dh_prime and produced a non-256-byte auth_key, Telegram RSA silently reduced blocks at/above the modulus, SRP server accepted A >= p, `mod_pow` accepted negative exponent/modulus, and `CtrStream` accepted non-32-byte keys. Table-based AES is not constant-time; do not treat any of this as audited for production.
- The opt-in live test-DC probe derives handshake nonces deterministically from its timestamp; the resulting auth key is for test diagnostics only and must never be reused for a real account.
- `std.Unsafe` is not used in this repository. Report any finding that would require memory unsafety as a security issue.

## Supported protocol scope

The library targets Telegram MTProto 2.0 with the pinned layer 238 schemas. It is not affiliated with or endorsed by Telegram; use at your own risk and comply with Telegram's terms of service and rate limits.