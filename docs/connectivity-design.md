# How the arm talks to the cluster

Status: draft for review · 2026-12-20

## Goal

Control the ESP32 robot arm from a GUI on the local PC, with the backend running
in the k8s cluster. The arm must accept joint commands with low latency, report
its state, and stop safely if the link drops.

## Constraints that drive the choice

- **Bluetooth is short range.** BLE reaches roughly 10 m indoors. A k8s pod can
  only use Bluetooth if the node it runs on has a radio and sits within that
  range of the arm, which ties the workload to one physical machine and defeats
  most of the point of k8s.
- **The ESP32 has Wi-Fi and BLE on the same chip** (classic ESP32 also has
  Bluetooth Classic; S3/C3 are BLE only). They share one antenna, so running both
  heavily at once costs throughput, but light BLE use alongside Wi-Fi is fine.
- **Safety.** Whatever transport we pick, the firmware needs a watchdog: if no
  command or heartbeat arrives within a timeout, hold position or go limp.

## Options

### A. ESP32 on Wi-Fi, talking to the cluster over MQTT or WebSocket

```
PC GUI ──HTTPS/WS──▶ backend (k8s) ──MQTT──▶ broker (k8s) ◀──MQTT/Wi-Fi── ESP32
```

- The ESP32 opens an outbound connection to a broker (Mosquitto or EMQX) or a
  WebSocket endpoint exposed by the cluster. No inbound ports on the arm.
- **MQTT** gives topics, retained status, and a Last Will message so the backend
  knows immediately when the arm goes offline. Mature libraries exist for
  ESP-IDF (`esp-mqtt`) and Arduino (`PubSubClient`, `AsyncMqttClient`).
- **WebSocket** is one fewer service to run, but we would rebuild presence,
  reconnect handling and fan-out ourselves.
- Pros: no extra hardware, works anywhere the arm has Wi-Fi, the cluster is the
  real hub, several clients can watch the arm at once.
- Cons: needs Wi-Fi credentials on the device (solved with BLE provisioning, see
  below); latency is LAN latency plus the broker hop, typically 5 to 30 ms on a
  home network, more if the cluster is in the cloud.

### B. Local Bluetooth bridge on the PC or a Raspberry Pi

```
PC GUI ──▶ backend (k8s) ──MQTT/WS──▶ bridge (PC or Pi) ──BLE──▶ ESP32
```

- A small bridge process near the arm speaks BLE (GATT) to the ESP32 and
  forwards to the cluster over the network.
- Pros: keeps the ESP32 on Bluetooth only, which matches the original idea;
  the bridge can be a k8s node (a Pi joined to the cluster with a node label and
  host D-Bus access for BlueZ).
- Cons: an extra moving part that must be near the arm and always on; BLE
  pairing and reconnect on Linux (BlueZ) is the flakiest piece of this stack;
  two hops instead of one.

### C. Direct Bluetooth from the PC app, k8s only for extras

```
PC GUI ──BLE──▶ ESP32
   └──HTTPS──▶ backend (k8s): presets, logs, recorded motions
```

- The desktop app drives the arm directly over BLE. The cluster stores
  presets, motion recordings and telemetry, but is not in the control path.
- Pros: lowest latency, simplest firmware, works with the cluster down.
- Cons: the arm can only be controlled from a PC within Bluetooth range, which
  makes "remote" control impossible; the cluster becomes optional rather than
  the backbone.

## Comparison

| | A. Wi-Fi + MQTT | B. BLE bridge | C. Direct BLE |
|---|---|---|---|
| Extra hardware | none | PC/Pi near arm | none |
| Control from anywhere | yes | yes | no, within ~10 m |
| Moving parts | ESP32, broker | ESP32, bridge, broker | ESP32, PC app |
| Typical command latency | 5–30 ms (LAN) | 20–60 ms | 10–30 ms |
| Arm online/offline detection | built in (Last Will) | bridge must report | app only |
| Firmware complexity | medium | medium | low |
| Fits k8s as the hub | best | good | weak |

Latency figures are rough expectations for a home network, not measurements.

## Recommendation: Option A with MQTT, Bluetooth used for setup

- The ESP32 connects over Wi-Fi to a Mosquitto broker running in the cluster
  (exposed via a LoadBalancer/NodePort on port 8883 with TLS, or 1883 on a
  trusted LAN).
- A backend service in k8s exposes a REST + WebSocket API to the PC GUI and
  relays commands to MQTT. The GUI never talks to the arm directly, so access
  control and logging live in one place.
- **Bluetooth stays in the picture for provisioning:** on first boot, or when a
  button is held, the ESP32 advertises over BLE so the PC app can send Wi-Fi
  credentials and the broker address (ESP-IDF's `wifi_provisioning` component
  does this out of the box). That keeps credentials out of the firmware image.
- Option B remains a fallback if the arm has to work somewhere without Wi-Fi;
  the protocol below is transport-agnostic, so a bridge could be added later
  without changing the firmware's message handling.

## Command protocol (sketch)

JSON over MQTT, one device ID per arm. Angles in degrees, times in ms.

### Topics

| Topic | Direction | Retained | Purpose |
|---|---|---|---|
| `arm/{id}/cmd` | cluster → arm | no | commands |
| `arm/{id}/state` | arm → cluster | no | joint state, ~10–20 Hz while moving, 1 Hz idle |
| `arm/{id}/status` | arm → cluster | yes | `online` / `offline` (Last Will), firmware info |
| `arm/{id}/ack` | arm → cluster | no | result of each command |

### Commands (`arm/{id}/cmd`)

Every command carries `v` (protocol version), `type`, and a `seq` the arm echoes
in its ack.

Move joints to absolute angles:

```json
{
  "v": 1,
  "type": "move",
  "seq": 42,
  "joints": [90.0, 45.0, 120.0, 90.0, 10.0, 30.0],
  "duration_ms": 800
}
```

Move a subset of joints (by index):

```json
{ "v": 1, "type": "move", "seq": 43, "joints": { "0": 75.0, "5": 0.0 }, "duration_ms": 300 }
```

Other commands:

```json
{ "v": 1, "type": "home", "seq": 44 }
{ "v": 1, "type": "stop", "seq": 45 }
{ "v": 1, "type": "enable", "seq": 46, "on": false }
{ "v": 1, "type": "ping", "seq": 47 }
```

- `stop` halts all motion immediately and holds position.
- `enable` with `on: false` releases the servos (torque off).
- `ping` doubles as the heartbeat. If the arm hears nothing for 1 s while
  moving, it stops on its own.

### Ack (`arm/{id}/ack`)

```json
{ "seq": 42, "ok": true }
{ "seq": 43, "ok": false, "error": "joint_limit", "joint": 5 }
```

Error codes: `joint_limit`, `bad_request`, `disabled`, `busy`, `fault`.

### State (`arm/{id}/state`)

```json
{
  "v": 1,
  "ts": 1734725652123,
  "joints": [89.6, 45.1, 119.8, 90.0, 10.0, 30.2],
  "target": [90.0, 45.0, 120.0, 90.0, 10.0, 30.0],
  "moving": true,
  "enabled": true,
  "battery_v": 7.4,
  "rssi": -58,
  "fault": null
}
```

`joints` is the commanded servo position unless the servos report feedback
(for example serial bus servos), in which case it is the measured angle.

### Status (`arm/{id}/status`, retained)

```json
{ "state": "online", "fw": "0.1.0", "joints": 6, "limits": [[0,180],[15,165],[0,180],[0,180],[0,180],[0,90]] }
```

The Last Will sets this to `{ "state": "offline" }` when the connection drops,
so the GUI can grey out the controls.

## Open questions

1. Servo count and type (hobby PWM like MG996R/SG90, or serial bus servos like
   Feetech STS/SCS or Dynamixel that report position).
2. Driver board: PCA9685 over I2C, direct ESP32 PWM pins, or a bus servo adapter.
3. Which ESP32 variant (classic, S3, C3).
4. Where the k8s cluster runs: same LAN as the arm, or in the cloud. This
   decides whether the broker can sit on the LAN or needs TLS and auth exposed
   to the internet.
5. Power supply for the servos and whether battery voltage should be reported.
