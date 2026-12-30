# Getting started with bloodmt

This guide covers setup, verification and the mental model of the library.

## 1. Prerequisites

- Blood `0.0.27` pinned in `workspace.blood` (set `BLOOD_TOOLCHAIN_AUTO=1` in non-interactive shells).
- Clang 16+ to build binaries.

```sh
blood --version
```

## 2. Install

```sh
blood pkg add github:BlindMaster24/bloodmt@v1.1.0
```

Or work inside the repository. Run the full local gate:

```sh
blood check
blood test
blood lint
blood build bloodmt.examples.hello.main -o hello
./hello
```

Expected output: `hello from bloodmt (MTProto layer 238)`.

## 3. How the layers fit together

```
TL codecs (src/tl, src/generated)     domain builders (messages/channels/...)
        |                                          |
crypto (AES, RSA, SRP-6a, MTProto KDF)   auth handshake/builders/login flow
        |                                          |
session (msg ids, encryption, acks)  <---  envelope/auth-key id
        |
transport framing (abridged/intermediate/full/obfuscated2) + WSS (pkg/http)
        |
Tcp/Obfuscated/Wss transports + Client / ObfuscatedClient / WssClient
        |
typed RPC, client actions, updates runtime, upload/download orchestration
```

1. **TL** encodes/decodes typed Telegram values without I/O.
2. **Crypto** provides AES modes, MTProto 2.0 payload encryption, RSA and BigInt helpers.
3. **Auth** performs the unencrypted DH handshake and builds plain auth requests.
4. **Session** assigns message ids/sequence numbers, encrypts requests, tracks acks and decodes envelopes into `IncomingEvent`s.
5. **Transport** frames packets and moves bytes over TCP (plain or obfuscated2) or WSS (one raw MTProto packet per binary WebSocket message).
6. **Client** combines session and transport for blocking RPC; typed RPC, pagination/action helpers, the updates runtime and upload/download orchestration compose the blocking `Client`.

## 4. First steps

- Read [GUIDE.md](GUIDE.md) for each module's public API.
- Copy small examples from [COOKBOOK.md](COOKBOOK.md).
- Run targeted tests, for example `blood test tests/session_tests.blood`.
- Inspect generated TL constructors in `src/generated/api.blood` and `src/generated/mtproto.blood`.

## 5. What works today and what is next

`v1.1.0` covers the core MTProto 2.0 layer: handshake, auth request builders, encrypted sessions, transports, updates state persistence and blocking clients. Current `main` (unreleased, planned `1.2.0`, 360 tests) adds SRP-6a (2FA) and QR login flows, WSS transport, update difference loops with MessageBox sequencing and typed event dispatch, entity cache/PeerRef addressing, pluggable session stores, IPv6/proxy/MTProxy transports, concurrent pooled invoke, media upload/download with CDN and parallel transfer, typed RPC on every transport, reconnect/multi-DC helpers, a deterministic fake-DC harness and opt-in live test-DC probes.

Still open, prioritized in [PLAN.md](PLAN.md) (P0/P1/P2 for 1.2.0) and [ROADMAP.md](ROADMAP.md):

- Socket wiring for MessageBox/events and typed RPC over the invoke actor (P1).
- MTProxy fake-TLS (`ee`) handshake and SQLite `SessionStore` (P2).
- Full TL API closure beyond the current generated root subset (1,329 structs / 152 unions/enums today).

## 6. Security notes

- Never log auth keys, session state, message keys, passwords or API hashes.
- Tests use deterministic fake auth keys; never reuse them against real DCs.
- Blood's crypto/networking packages are pre-alpha; treat the stack as research-grade until audited. See [SECURITY.md](../SECURITY.md).

## Troubleshooting

- **Generated code missing** — run the two generators described in the README.
- **`std.sys.Net` capability error in tests** — wrap loopback tests in `provide { std.sys.Net.Live }`.
- **File persistence tests fail** — provide `std.sys.SystemFs` and `std.sys.SystemEnv` and use `std.r#test.TempDir`.
- **Lint warning about string literal clones** — string literals own their value; pass them directly.