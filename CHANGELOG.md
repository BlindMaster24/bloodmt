# Changelog

All notable changes to this project.

## [1.0.0] - 2026-12-28

First stable release on Blood 0.0.25 (126 tests, green CI): TL generator/codecs, MTProto 2.0 crypto, auth handshake + builders, abridged/intermediate/full/obfuscated2 transports, sessions (RPC/acks/errors/salts/containers/ping/pong/persistence), SessionPool + DC options, UpdatesState persistence, high-level plain and obfuscated clients. See docs/ROADMAP.md for the post-1.0 additive backlog.

## [1.1.0] - 2026-12-28

Additive release (128 tests): high-level bloodmt.Client (plain TCP) and ObfuscatedClient, expanded generated TL API closure (help.getConfig, auth.sendCode/signIn/logOut, updates/messages roots), new_session_created/pong parsing, SessionPool/UpdatesState file persistence, auth signUp/cancelCode/resendCode/resetAuthorizations builders.

## [Unreleased]

- Pre-release development on Blood 0.0.25: crypto/session/transport/updates/auth helpers, tests and docs.
