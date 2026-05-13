# BLE Mesh Communication Design

## Wireless Networking Protocol
The project uses **Bluetooth Low Energy** as the wireless networking protocol.

BLE is used for the following communication links:
1. Mesh flooding between fixed sensor nodes
2. Passive BLE receive from mesh to mobile node
3. Nordic UART Service (NUS) between mobile node and base node

The base node forwards received data to the PC dashboard over USB serial. The PC issues commands back into the network via JSON over the same serial link.

## Network Topology
```text
Thingy:52 Sensor Nodes (1–5)
    [BLE mesh flooding between nodes]
        ↓ BLE (passive receive)
nRF52840 Mobile Node
        ↕ BLE NUS (permanent)
nRF52840 Base Node
        ↕ USB Serial (JSON)
PC Dashboard
```

## Why This Is a BLE Mesh
The fixed sensor nodes do not communicate directly with a central node. Instead, each node broadcasts its own readings and rebroadcasts readings received from neighbouring nodes, propagating data hop-by-hop across the mesh until it reaches the mobile node. This allows the system to cover a large sparse indoor space without requiring every node to be in direct range of the mobile node or base node.

The data path is:
```text
measure → flood → receive → relay → forward
```

## Command and Acknowledgement Flow

```mermaid
sequenceDiagram
    participant PC as PC Dashboard
    participant B as Base Node
    participant M as Mobile Node
    participant S1 as Sensor Node 1
    participant S2 as Sensor Node 2
    participant S3 as Sensor Node 3
    participant S4 as Sensor Node 4
    participant S5 as Sensor Node 5

    PC->>B: JSON command (e.g. start measuring)
    B->>M: Relay command over NUS
    M->>S1: Flood command into mesh
    S1->>S2: Flood command
    S2->>S3: Flood command
    S3->>S4: Flood command
    S4->>S5: Flood command

    S1->>M: ACK flooded back
    S2->>S1: ACK flooded back
    S3->>S2: ACK flooded back
    S4->>S3: ACK flooded back
    S5->>S4: ACK flooded back

    M->>B: Forward ACKs over NUS
    B->>PC: Report ACK status
    Note over B,PC: Alert raised if any node fails to ACK
```

## Data Flooding and Relay Flow

```mermaid
sequenceDiagram
    participant S1 as Sensor Node 1
    participant S2 as Sensor Node 2
    participant S3 as Sensor Node 3
    participant S4 as Sensor Node 4
    participant S5 as Sensor Node 5
    participant M as Mobile Node
    participant B as Base Node
    participant PC as PC Dashboard

    S1->>S1: Wake, sample sensors
    S1->>S2: Flood sensor record

    S2->>S2: Wake, sample sensors
    S2->>S3: Flood sensor records

    S3->>S3: Wake, sample sensors
    S3->>S4: Flood sensor records

    S4->>S4: Wake, sample sensors
    S4->>S5: Flood sensor records

    S5->>S5: Wake, sample sensors
    S5->>M: Flood sensor records

    S4->>M: Flood sensor records
    S3->>M: Flood sensor records
    S2->>M: Flood sensor records
    S1->>M: Flood sensor records

    M->>B: Relay records over NUS
    B->>PC: Forward over USB serial
    PC->>PC: Update dashboard
```

## Message Types
| Message | Direction | Purpose |
|---|---|---|
| `CMD_MEASURE` | PC → base → mobile → mesh | Command nodes to wake and begin sampling |
| `CMD_SLEEP` | PC → base → mobile → mesh | Command nodes to enter sleep |
| `CMD_ACK` | Mesh → mobile → base → PC | Node acknowledgement of received command |
| `SENSOR_RECORD` | Node → mesh → mobile → base | Flooded sensor reading with node ID and message ID |
| `ALERT` | Base → PC | Raised when a node fails to acknowledge within timeout |

## Example Sensor Record
```json
{
  "node_id": "NODE_1",
  "message_id": 42,
  "timestamp_s": 120,
  "temperature_c": 24.3,
  "humidity_percent": 58.2,
  "eco2_ppm": 812,
  "tvoc_ppb": 143
}
```

## Reliability Features
The BLE mesh communication design includes:
- **message IDs** — each flooded message carries a unique ID so nodes can detect and discard already-seen messages, preventing indefinite echoing across the mesh,
- **command acknowledgement** — each node ACKs received commands back through the mesh to the base node,
- **node registry** — the base node maintains a list of expected nodes and checks all ACKs are received before proceeding,
- **alert on missing ACK** — if a node fails to acknowledge within a timeout, an alert is raised and must be acknowledged by management before the system proceeds with available nodes,
- **permanent NUS connection** — the mobile node maintains a continuous connection to the base node, avoiding repeated connection overhead,
- **JSON command interface** — the PC issues structured commands to the network via serial, allowing runtime control of node behaviour.