# Development log

## 2026-12-27
- Fetched and pinned TL schemas (tdesktop layer 237) with PROVENANCE.md. Reason: reproducible TL generation.
- Created workspace manifests, hello example, AGENTS/PLAN/DESIGN docs.

## 2026-12-27 — TL parser coverage, AES
- TL parser parses 2755 of 2775 schema lines (20 core lines skipped, 0 failures); verified by `audit_schemas` test and `bloodmt.tlgen.main`.
- Added AES-256 ECB/IGE/CTR with NIST and OpenSSL vectors; 5 tests. Reason: MTProto payload encryption needs audited AES modes.
- BigInt big-endian encode/decode, mod_pow, RSA PKCS#1 v1.5 type-2 encryption; verified by small mod_pow tests and a 2048-bit reference ciphertext (4 tests).
- MTProto 2.0 msg_key, AES key/IV derivation and encrypt/decrypt_payload; verified against an independent OpenSSL-derived vector (3 tests).
- Transport framing: abridged (short/long), intermediate, full with CRC-32 and NeedMore/Invalid decode statuses; 5 tests.
- TL binary codec primitives (little-endian ints, TL bytes/strings with alignment, fixed arrays, TlError); 4 tests.
- TL generator for core `mtproto.tl`: typed structs/unions and encode/decode functions; generated code compiles and roundtrips ResPQ, PQInnerDataUnion, FutureSalts and truncation error (4 tests).
- TL generator supports flags bitmasks, optional fields and true flags; unit tests cover pascal naming, flags output and union enums.
- MTProto envelopes: auth_key_id, unencrypted messages, encrypted roundtrip with tamper/wrong-direction rejection; 4 tests.
- BigInt number theory: gcd, Miller-Rabin, Pollard rho and semiprime factorization; 4 tests including 64-bit semiprime.
- API TL subset generator with dependency closure, flags2 bitfield support and keyword-safe field names; generated 68 structs compile; roundtrip tests for flags, longs, vectors of unions and optional union flags (4 tests); codegen flags2 test.
- MTProto containers, rpc_result and MsgsAck codecs with malformed-input tests (4 tests).
- Corrected MTProto 2.0 AES key/IV derivation to SHA-256 (verified against Telethon mtprotostate.py) with regenerated vector; added MsgState msg_id/seq_no generator matched to Telethon semantics (3 tests).
- Telegram RSA auth encryption (SHA1(data)+data+padding) and RSA fingerprint vectors (first Telegram server key), aux_hash and calc_new_nonce_hash (Telethon semantics); 3 tests.
- DH exchange helpers: derive_key_iv (Telethon vector), dh_validate_safe/dh_validate, dh_mod_pow (3 tests).
- TL generator maps TL `string` to Vec<u8> (arbitrary binary byte sequences like pq/dh_prime/g_a/g_b), avoiding UTF-8 validation failures in real handshakes; regenerated core and API code, tests updated (63 pass).
- Auth exchange helpers (req_pq_multi, ResPQ, PQInnerData variants, encrypted ServerDH answer per spec SHA1(answer)+answer+0..15 padding, client_DH encrypted answer padded to 16, dh_gen verification) with 5 tests; relaxed auth_key minimum length to 120; minimal big-endian encoding; 68 tests pass.
- Expanded API subset roots (13 roots); generated 966 structs/113 unions (47,247 lines) compiles; AuthSignIn optional flags roundtrip test; flags unused-variable lint fixed.
- Added FrameStream partial-read reassembly for abridged/intermediate/full transports (1 test).
- TcpTransport over std.sys.Net (connect/send_packet/recv_packet/close) for abridged/intermediate/full framing; loopback tests verify frames and EOF (3 tests). Suite 73 tests.
- Pure HandshakeClient state machine + perform_handshake; offline simulated-server test drives full handshake (ReqPqMulti, ResPQ, RSA-encrypted ReqDHParams, AES-IGE ServerDHParamsOk, SetClientDHParams, DhGenOk, shared auth key match on both sides) plus wrong-fingerprint/malformed rejection (2 tests). Suite 75 tests.
- UpdatesState tracker: check_pts/pts advance, check_seq/seq advance, date advance with monotonic behavior; 3 tests.
- Session layer (src/mtproto/session.blood): Session state, next_request encrypts RPC request with seq/msg_id/salt, receive_packet decrypts server packets, detects rpc_result/rpc_error/msgs_ack/bad_server_salt/containers, updates salt; 5 tests.
- Added call_over_tcp: sends RPC request over TcpTransport, decrypts incoming packets, matches rpc_result/rpc_error by msg_id; loopback encrypted test. 6 session tests (84 total).
- Session acks: content-related server messages (odd seq_no) queue ack ids; drain_acks builds a content-unrelated msgs_ack envelope (even seq_no) and clears queue; 1 test (85 total).
- Added src/auth/api.blood TL request builders for auth.importBotAuthorization, auth.logOut and auth.exportAuthorization; 1 test (86 total).
- Added src/mtproto/pool.blood SessionPool (per-DC auth keys, main/media DC selection) and DcOption; 1 test (87 total).
- Added src/mtproto/persist.blood: versioned binary encode/decode of Session state; 2 tests (89 total).
- Added next_container: encrypts outer container with content-related inner entries and outer even seq; 1 test (90 total).
- Added save_session_file/load_session_file persistence helpers; 1 test (91 total).
- Added src/updates/api.blood builders get_state/get_difference using generated TL codecs; 1 test (92 total).
- Added framing fault tests (byte-wise partial stream, oversized abridged/full, corrupted CRC); 2 tests (94 total).
- Added adjust_time_offset for MsgState server time sync; 1 test (95 total).
- Added default production/test DC option tables (production_dc/test_dc/default_dc); 1 test (96 total).
- Added auth.sendCode request builder with default CodeSettings; 1 test (97 total).
- Added encode_msgs_ack payload builder and reused it in drain_acks; 1 test (98 total).
- Added BigInt mod_inverse helper (extended Euclidean) and try_rem/div public wrappers; 1 test (99 total).
- Added future_salts encode/decode and pick_salt active-salt selector; 1 test (100 total).
- Added Session.apply_future_salts using future_salts decode + pick_salt; 1 test (101 total).
- Added auth.importAuthorization TL builder; 1 test (102 total); README feature summary updated.
- Added encode_get_future_salts request builder; 1 test (103 total).
- Added binary UpdatesState persistence (updates/persist.blood); 1 test (104 total).
- Added is_content_related and used it in session ack queueing; 1 test (105 total).
