# Examples

| Example | Build | Description |
|---|---|---|
| `hello` | `blood build bloodmt.examples.hello.main -o hello` | Prints `hello from bloodmt (MTProto layer 237)` and tests the pinned layer. |
| `demo_flow` | `blood build bloodmt.examples.demo_flow.main -o demo_flow` | Runs an offline end-to-end FakeDc flow: resolve username, send message, paginate history. |
| `live_test_dc` | `blood build bloodmt.examples.live_test_dc.main -o live_test_dc` | Opt-in live test-DC probe. Without `BLOODMT_LIVE_TEST_DC=1` plus endpoint/RSA-key env vars it prints a disabled notice and never touches the network. |
