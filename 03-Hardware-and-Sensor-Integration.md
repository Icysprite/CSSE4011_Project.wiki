# Hardware and Sensor Integration

## Hardware List
| Component | Quantity | Purpose |
|---|---:|---|
| Thingy:52 | 5 | Fixed environmental sensor nodes |
| nRF52840 board | 2 | Mobile node and base node |
| Buzzer | 1 | Audio alert for poor air quality at base node |
| Laptop / PC | 1 | Dashboard and data logging |

## Fixed Sensor Nodes
The fixed sensor nodes use Thingy:52 boards. These boards are suitable for this project because they support Bluetooth Low Energy and include built-in environmental sensors.

Each fixed sensor node will:
- wake periodically after a configured sleep interval,
- enter a short listen window to receive commands propagated through the mesh,
- acknowledge received commands back through the mesh,
- begin sampling and flooding data upon receiving a wake/measure command,
- broadcast readings into the mesh and rebroadcast readings received from neighbouring nodes,
- return to sleep upon receiving a sleep command or if no command is heard within the listen window.

## Sensor Data

The Thingy:52 includes the following sensors relevant to this project:

| Sensor | Data | Purpose |
|---|---|---|
| HTS221 | Temperature, Humidity | Indoor comfort evaluation |
| CCS811 | eCO2, TVOC | Air quality indication |

All readings will include a timestamp for data freshness tracking and a record ID for ordering and duplicate prevention.

## Mobile Node
The mobile node uses an nRF52840 board. It passively receives data flooded through the BLE mesh and relays it to the base node.

The mobile node will:
- passively listen for BLE advertisements flooded from sensor nodes in range,
- receive environmental readings propagated through the mesh,
- maintain a permanent NUS connection to the base node,
- forward received data continuously to the base node over NUS,
- relay commands received from the base node back into the mesh.

## Base Node
The base node uses an nRF52840 board and remains connected to the PC by USB.

The base node will:
- maintain a permanent NUS connection to the mobile node,
- forward received sensor data to the PC over USB serial,
- receive JSON commands from the PC and relay them to the mobile node,
- trigger the buzzer when an air quality alert threshold is crossed.

## Actuator / Status Output
A buzzer is the planned actuator for this project, connected to the base node. It will provide a local audio alert when air quality readings are classified as poor. Additional status outputs such as an LED, display, or dashboard notification may also be considered as the project develops.

Possible system states and outputs include:

| System State | Output Example |
|---|---|
| Poor air quality detected | Buzzer alert |
| Node failed to acknowledge | Dashboard alert |
| Data received successfully | Dashboard notification |
| BLE transfer error | Dashboard error indicator |