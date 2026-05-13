# System Architecture

## System Overview
The system consists of four main components:
1. Fixed sensor nodes
2. Mobile node
3. Base node
4. PC dashboard

## Node Roles
| Node | Planned Hardware | Role |
|---|---|---|
| Fixed Sensor Node 1 | Thingy:52 | Samples environmental data and participates in BLE mesh flooding |
| Fixed Sensor Node 2 | Thingy:52 | Samples environmental data and participates in BLE mesh flooding |
| Fixed Sensor Node 3 | Thingy:52 | Samples environmental data and participates in BLE mesh flooding |
| Fixed Sensor Node 4 | Thingy:52 | Samples environmental data and participates in BLE mesh flooding |
| Fixed Sensor Node 5 | Thingy:52 | Samples environmental data and participates in BLE mesh flooding |
| Mobile Node | nRF52840 | Passively receives flooded mesh data and relays it to the base node via NUS |
| Base Node | nRF52840 | Bridges NUS link to PC over USB serial; triggers buzzer alert on poor air quality |
| Dashboard | Laptop / PC | Displays and analyses collected data; issues commands to the network via JSON |

## High-Level System Flow
```text
Thingy:52 Sensor Node 1 ←→ Thingy:52 Sensor Node 2
                                    ↕ BLE Flooding
         Thingy:52 Sensor Node 3 ←→ Thingy:52 Sensor Node 4
                                    ↕
              Thingy:52 Sensor Node 5
                        ↓ BLE (passive receive)
              nRF52840 Mobile Node
                        ↕ BLE NUS (permanent)
               nRF52840 Base Node
                        ↕ USB Serial (JSON)
                     PC Dashboard
```

## System Block Diagram
```mermaid
flowchart LR
    subgraph mesh["BLE Mesh (Thingy:52 Sensor Nodes)"]
        A1["Node 1"] <-->|flood| A2["Node 2"]
        A2 <-->|flood| A3["Node 3"]
        A3 <-->|flood| A4["Node 4"]
        A4 <-->|flood| A5["Node 5"]
        A2 <-->|flood| A4
    end
    mesh -->|BLE passive receive| C["nRF52840 Mobile Node\nBLE passive listener\nNUS relay"]
    C <-->|BLE NUS permanent| D["nRF52840 Base Node\nNUS bridge\nBuzzer alert"]
    D <-->|USB Serial JSON| E["PC Dashboard\nVisualisation\nEnvironmental analysis"]
```

## Top-Level Software Flowcharts

### Sensor Node (Thingy:52)

```mermaid
flowchart TD
    A([Start]) --> B[Initialise BLE and sensors]
    B --> C[Enter sleep]
    C --> D[Open listen window]
    D --> E{Command received?}
    E -->|No| C
    E -->|Yes| F{CMD_MEASURE?}
    F -->|No| C
    F -->|Yes| G[Send CMD_ACK via mesh]
    G --> H[Sample sensors]
    H --> I[Create sensor record with message ID]
    I --> J[Flood record into mesh]
    J --> K[Rebroadcast records received from neighbours]
    K --> L[Open listen window]
    L --> M{CMD_SLEEP received?}
    M -->|Yes| C
    M -->|No| H
```

### Mobile Node to Sensor Nodes

```mermaid
flowchart TD
    A([Start]) --> B[Initialise BLE scanner and NUS client]
    B --> C{Carrying sleep command?}

    C -->|Yes| D[Scan for sensor nodes]
    D --> E{Sensor node found?}
    E -->|No| D
    E -->|Yes| F[Connect to sensor node over NUS]
    F --> G[Send sleep command]
    G --> H[Wait for sensor node ACK]
    H --> I{ACK received?}

    I -->|Yes| J[Mark sensor node as acknowledged]
    I -->|No| K[Disconnect and retry later]

    J --> L{All sensor nodes acknowledged?}
    L -->|No| D
    L -->|Yes| M[Stop broadcasting sleep command]
    M --> N[Clear sleep command from mobile buffer]
    N --> C

    K --> D

    C -->|No| O[Listen for environmental data from sensor nodes]
    O --> P{Sensor data received?}
    P -->|No| O
    P -->|Yes| Q[Check node ID and record ID]
    Q --> R{Record already received?}
    R -->|Yes| O
    R -->|No| S[Store environmental record in mobile buffer]
    S --> T[Optionally send ACK to sensor node]
    T --> O
```

### Mobile Node to Base Node

```mermaid
flowchart TD
    A([Start]) --> B[Initialise BLE NUS client]
    B --> C[Scan for base node]
    C --> D{Base node found?}

    D -->|No| C
    D -->|Yes| E[Connect to base node over NUS]

    E --> F{Sensor records in buffer?}
    F -->|Yes| G[Send buffered records to base]
    G --> H[Wait for base ACK]
    H --> I{ACK received?}

    I -->|Yes| J[Remove uploaded records from buffer]
    I -->|No| K[Keep records for next upload attempt]

    J --> L{Command received from base?}
    K --> L
    F -->|No| L

    L -->|Yes| M[Store command for sensor nodes]
    L -->|No| E

    M --> E
```

### Base Node (nRF52840)

```mermaid
flowchart TD
    A([Start]) --> B[Initialise NUS, USB serial, and buzzer]
    B --> C[Connect to mobile node over NUS]
    C --> D{Data received from mobile node?}

    D -->|Yes| E[Forward sensor record to PC over USB serial]
    E --> F{Air quality threshold crossed?}
    F -->|Yes| G[Trigger buzzer]
    F -->|No| H[Check node registry for ACKs]
    G --> H

    H --> I{All nodes acknowledged?}
    I -->|Yes| D
    I -->|No| J{Timeout reached?}
    J -->|No| D
    J -->|Yes| K[Raise alert to PC]

    K --> L{Alert acknowledged by management?}
    L -->|No| K
    L -->|Yes| D

    D -->|No| M{JSON command received from PC?}
    M -->|No| D
    M -->|Yes| N[Relay command to mobile node over NUS]
    N --> D
```


## Data Flow
1. Each sensor node wakes periodically on an RTC interrupt and enters a listen window, scanning for a command propagated through the mesh.
2. On receiving a command, each node acknowledges via the same flooding path. The base node checks received acknowledgements against its node registry. If a node fails to acknowledge within the timeout, an alert is raised and must be acknowledged by management before the system proceeds with available nodes.
3. Nodes begin sampling environmental data and broadcast their readings into the mesh.
4. Each node also rebroadcasts readings it receives from neighbouring nodes, propagating data hop-by-hop across the mesh.
5. The mobile node passively receives flooded data from whichever mesh nodes are in range and forwards it continuously to the base node over a permanent NUS connection.
6. The base node forwards received data to the PC over USB serial.
7. The PC processes readings, updates the dashboard, and triggers a buzzer alert via the base node if air quality classification indicates a poor threshold has been crossed.
8. The PC may also issue commands (e.g. adjust sampling interval) via JSON over serial, which propagate back through the mobile node into the mesh.

## Power-Aware Architecture
The fixed sensor nodes do not continuously sample or transmit. Instead, they:
- sleep in a low-power state by default,
- wake periodically to open a short listen window,
- return to sleep if no command is received,
- begin continuous sampling and flooding upon receiving a `CMD_MEASURE`,
- continue sampling until explicitly commanded to stop via `CMD_SLEEP`.

This approach significantly reduces radio usage and extends battery life compared to continuous transmission. As a practical example, in a sparse indoor environment such as a library, nodes can be commanded to sample during busy periods and put to sleep during quiet hours, without any change to the underlying power architecture.