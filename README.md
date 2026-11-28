# viska

*Quiet MQTT 3.1.1 in [Dunder](https://github.com/Mik-pe/dunder).*

`viska` (*Swedish: "to whisper"*) is a zero-dependency MQTT 3.1.1 implementation written in pure Dunder: wire codec, topic matcher, synchronous TCP client, an embeddable multiplexed TCP + WebSocket broker, and a standalone CLI.

## Features

- **Zero external dependencies** — built solely on Dunder's standard library (`std.net`, `std.bytes`, `std.base64`, `std.map`, `std.sync`, `std.time`), producing compact native binaries (~205 KB on ARM64 Linux) with no third-party packages or C libraries.
- **MQTT 3.1.1 wire codec** (`viska.packet`) — all 14 control packet types, incremental streaming decoder, remaining-length codec, and strict fixed-header flag validation.
- **Spec-compliant topic matching** (`viska.topic`) — `+` and `#` wildcards, parent-level `#` matching, and MQTT 3.1.1 §4.7.2 `$`-prefix isolation.
- **Embeddable TCP + WebSocket broker** (`viska.broker`) — single-loop `PollSet` multiplexer serving native MQTT over TCP and RFC 6455 MQTT over WebSocket (`Sec-WebSocket-Protocol: mqtt` / `mqttv3.1`) simultaneously:
  - QoS 0 and QoS 1 (`PUBACK`)
  - Retained messages (set, deliver on subscribe, clear with empty payload)
  - De-duplicated wildcard fan-out at highest granted QoS
  - Last Will & Testament (LWT) on unexpected disconnect or keepalive timeout
  - Client ID takeover (§3.1.4)
  - Optional constant-time username/password authentication
  - Graceful shutdown via `std.sync.CancelToken`
- **Synchronous TCP client** (`viska.client`) — `connect`, `publish`, `subscribe`, `unsubscribe`, `ping`, `poll_message`, LWT, credentials, and automatic QoS 1 `PUBACK`.
- **RFC 6455 WebSocket framing + built-in SHA-1** (`viska.ws`) — HTTP Upgrade handshake and masked/unmasked binary, ping/pong, and close frames.

## Quick start

```sh
# Run unit tests + live TCP and WebSocket broker integration tests
dunder test

# Run the self-contained embedded broker + pub/sub demo
dunder run --example pubsub

# Run the CLI
dunder run --example viska -- broker --host 127.0.0.1 --port 1883 --ws-port 9001
dunder run --example viska -- sub --topic "sensors/#" --port 1883
dunder run --example viska -- pub --topic "sensors/temp" --message "21.5" --qos 1 --retain
```

## Use as a Dunder dependency

Add `viska` to your `dunder.toml`:

```toml
[dependencies]
viska = { git = "https://github.com/Mik-pe/viska.git", capabilities = ["network"] }
```

Import the modules you need:

```dunder
capability network

import std.net as net
import std.sync as sync
import viska.broker as broker
import viska.client as client
```

| Module | Purpose |
|---|---|
| `viska` | Version constants and topic helpers |
| `viska.topic` | MQTT 3.1.1 topic name/filter validation and wildcard matching |
| `viska.packet` | MQTT 3.1.1 packet types, encoder, and streaming decoder |
| `viska.ws` | RFC 6455 WebSocket handshake, framing, and SHA-1 |
| `viska.client` | Synchronous MQTT 3.1.1 TCP client |
| `viska.broker` | Embeddable multiplexed MQTT 3.1.1 TCP + WebSocket broker |

## Cross-compiling

Because `viska` uses no native C libraries, the CLI builds cleanly for any native Dunder target from macOS or Linux:

```sh
dunder build --example viska --target arm64-linux -o build/viska-arm64-linux
dunder build --example viska --target x86_64-linux -o build/viska-x86_64-linux
```

## License

[MIT](LICENSE)
