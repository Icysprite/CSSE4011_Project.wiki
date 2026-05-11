# System Architecture

## System Overview

The system consists of four main components:

1. Fixed sensor nodes
2. Mobile data mule
3. Base node
4. PC dashboard

## Node Roles

| Node | Planned Hardware | Role |
|---|---|---|
| Fixed Sensor Node 1 | Thingy:52 | Collects and stores environmental readings |
| Fixed Sensor Node 2 | Thingy:52 | Collects and stores environmental readings |
| Fixed Sensor Node 3 | Thingy:52 | Collects and stores environmental readings |
| Fixed Sensor Node 4 | Thingy:52 | Collects and stores environmental readings |
| Fixed Sensor Node 5 | Thingy:52 | Collects and stores environmental readings |
| Mobile Mule Node | nRF52840 board | Collects stored data from fixed nodes using BLE |
| Base Node | nRF52840 board | Receives data from mule and forwards it to PC |
| Dashboard | Laptop / PC | Displays and analyses collected data |

## High-Level System Flow

```text
Thingy:52 Sensor Node 1
Thingy:52 Sensor Node 2
Thingy:52 Sensor Node 3
Thingy:52 Sensor Node 4
Thingy:52 Sensor Node 5
        ↓ BLE
nRF52840 Mobile Mule
        ↓ BLE
nRF52840 Base Node
        ↓ USB Serial
PC Dashboard
```

## System Block Diagram

```mermaid
flowchart LR
    A1["Thingy:52 Sensor Node 1<br/>Environmental Sensors<br/>Local Record Buffer"] -->|BLE Collection| C["nRF52840 Mobile Mule<br/>BLE Central<br/>Record Storage"]
    A2["Thingy:52 Sensor Node 2<br/>Environmental Sensors<br/>Local Record Buffer"] -->|BLE Collection| C
    A3["Thingy:52 Sensor Node 3<br/>Environmental Sensors<br/>Local Record Buffer"] -->|BLE Collection| C
    A4["Thingy:52 Sensor Node 4<br/>Environmental Sensors<br/>Local Record Buffer"] -->|BLE Collection| C
    A5["Thingy:52 Sensor Node 5<br/>Environmental Sensors<br/>Local Record Buffer"] -->|BLE Collection| C

    C -->|BLE Upload| D["nRF52840 Base Node<br/>BLE Peripheral<br/>USB Serial Bridge"]
    D -->|USB Serial| E["PC Dashboard<br/>Visualisation<br/>Environmental Analysis"]
```

## Data Flow

1. Each fixed sensor node samples environmental data at a configured interval.
2. Each sample is stored as a timestamped record in the node’s local buffer.
3. The mobile mule scans for fixed sensor node BLE advertisements.
4. When a sensor node is found, the mule connects and requests stored records.
5. The fixed node transfers stored records to the mule.
6. The mule acknowledges successful reception.
7. The mule moves to the base node and uploads collected records.
8. The base node receives the uploaded records and forwards them to the PC dashboard.
9. The dashboard displays readings, data age, and environmental condition classification.

## Power-Aware Architecture

The fixed sensor nodes do not continuously stream data. Instead, they:

- sample periodically,
- buffer records locally,
- advertise availability using BLE,
- transfer data only when the mule connects,
- upload records in batches.

This reduces BLE radio usage compared with continuous transmission.