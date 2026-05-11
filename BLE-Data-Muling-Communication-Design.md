# BLE Data Muling Communication Design

## Wireless Networking Protocol

The project uses **Bluetooth Low Energy** as the wireless networking protocol.

BLE is used for two main wireless links:

1. Fixed sensor node to mobile mule
2. Mobile mule to base node

The base node then forwards the received data to the PC dashboard using USB serial.

## Network Topology

```text
Fixed Sensor Node 1
Fixed Sensor Node 2
Fixed Sensor Node 3
Fixed Sensor Node 4
Fixed Sensor Node 5
        ↓ BLE
Mobile Mule Node
        ↓ BLE
Base Node
        ↓ USB Serial
PC Dashboard
```

## Why This Is Data Muling

The fixed sensor nodes do not continuously stream data to the base. Instead, each node stores records locally. The mobile mule physically moves near each fixed node, collects the stored records, and later uploads them to the base node.

The data path is:

```text
store → carry → forward
```

## Sensor Node to Mule Protocol

```mermaid
sequenceDiagram
    participant S as Fixed Sensor Node
    participant M as Mobile Mule

    S->>S: Sample sensors periodically
    S->>S: Store record in local buffer
    S->>M: Advertise node ID and data availability
    M->>S: Connect over BLE
    M->>S: GET_RECORD_COUNT
    S->>M: Send RECORD_COUNT
    M->>S: GET_RECORDS
    S->>M: Send stored records
    M->>S: ACK_RECEIVED
    S->>S: Mark records as delivered
    M->>S: Disconnect
```

## Mule to Base Protocol

```mermaid
sequenceDiagram
    participant M as Mobile Mule
    participant B as Base Node
    participant PC as PC Dashboard

    M->>B: Connect over BLE
    M->>B: UPLOAD_START
    M->>B: Send collected records
    B->>M: ACK_UPLOAD
    M->>M: Clear uploaded records
    B->>PC: Forward data over USB serial
    PC->>PC: Update dashboard
```

## Message Types

| Message | Direction | Purpose |
|---|---|---|
| `ADV_NODE_STATUS` | Sensor node to mule | Advertises node ID and data availability |
| `GET_RECORD_COUNT` | Mule to sensor node | Requests number of stored records |
| `RECORD_COUNT` | Sensor node to mule | Reports number of stored records |
| `GET_RECORDS` | Mule to sensor node | Requests buffered sensor records |
| `SENSOR_RECORD` | Sensor node to mule | Transfers one sensor record |
| `ACK_RECEIVED` | Mule to sensor node | Confirms successful reception |
| `UPLOAD_START` | Mule to base | Starts upload session |
| `UPLOAD_RECORD` | Mule to base | Sends collected record to base |
| `ACK_UPLOAD` | Base to mule | Confirms upload success |

## Example Sensor Record

```json
{
  "node_id": "NODE_A",
  "record_id": 15,
  "timestamp_s": 120,
  "temperature_c": 24.3,
  "humidity_percent": 58.2,
  "pressure_hpa": 1012.6,
  "air_quality": 120,
  "battery_mv": 3900
}
```

## Reliability Features

The BLE communication design includes:

- node identification,
- record IDs,
- acknowledgement messages,
- duplicate prevention,
- local buffering,
- upload confirmation,
- stale-data detection.

These features make the wireless networking design more than a simple one-way BLE message.