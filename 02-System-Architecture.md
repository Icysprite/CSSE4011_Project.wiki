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
- sleep in a low-power state between cycles,
- wake on a periodic RTC interrupt,
- enter a short listen window to receive commands from the network,
- sample and flood data on confirmation,
- return to sleep until the next RTC cycle.

This approach significantly reduces radio usage and extends battery life compared to continuous transmission. As a practical example, in a sparse indoor environment such as a library, sampling activity could be tied to occupancy patterns — nodes commanded to sample more frequently during busy periods and less so during quiet hours — without any change to the underlying power architecture.