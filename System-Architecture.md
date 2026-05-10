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
| Fixed Sensor Node A | Thingy:52 | Collects and stores environmental readings |
| Fixed Sensor Node B | Thingy:52 | Collects and stores environmental readings |
| Mobile Mule Node | nRF52840 board | Collects stored data from fixed nodes using BLE |
| Base Node | nRF52840 board | Receives data from mule and forwards it to PC |
| Dashboard | Laptop / PC | Displays and analyses collected data |

## High-Level System Flow

```text
Thingy:52 Sensor Node A
Thingy:52 Sensor Node B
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
    A["Thingy:52 Sensor Node A<br/>Environmental Sensors<br/>Local Record Buffer"] -->|BLE Collection| C["nRF52840 Mobile Mule<br/>BLE Central<br/>Record Storage"]
    B["Thingy:52 Sensor Node B<br/>Environmental Sensors<br/>Local Record Buffer"] -->|BLE Collection| C
    C -->|BLE Upload| D["nRF52840 Base Node<br/>BLE Peripheral<br/>USB Serial Bridge"]
    D -->|USB Serial| E["PC Dashboard<br/>Visualisation<br/>Environmental Analysis"]
    D --> F["Status Output<br/>LED / Buzzer / Display"]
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