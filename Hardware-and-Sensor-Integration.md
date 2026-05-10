# Hardware and Sensor Integration

## Hardware List

| Component | Quantity | Purpose |
|---|---:|---|
| Thingy:52 | 2 | Fixed environmental sensor nodes |
| nRF52840 board | 1 | Mobile BLE data mule |
| nRF52840 board | 1 | BLE base node |
| Laptop / PC | 1 | Dashboard and data logging |
| LED / buzzer / display | 1 | Status output or warning actuator |

## Fixed Sensor Nodes

The fixed sensor nodes are planned to use Thingy:52 boards. These boards are suitable for this project because they support Bluetooth Low Energy and include built-in environmental sensors.

Each fixed sensor node will:

- read environmental sensor data,
- create timestamped records,
- store records locally,
- advertise node status over BLE,
- transfer stored records when the mule connects.

## Sensor Data

The system will collect available readings such as:

| Data | Purpose |
|---|---|
| Temperature | Indoor comfort evaluation |
| Humidity | Comfort and mould-risk indication |
| Pressure | Environmental trend and context |
| Air quality / gas reading, if available | Air-quality-related indication |
| Battery level | Sensor node health monitoring |
| Timestamp | Data freshness tracking |
| Record ID | Record ordering and duplicate prevention |

## Mobile Mule Node

The mobile mule uses an nRF52840 board. It will be carried near the fixed sensor nodes to collect stored data over BLE.

The mobile mule will:

- scan for fixed sensor nodes,
- identify valid nodes from advertisements,
- connect to selected nodes,
- request stored records,
- buffer received records,
- later upload collected records to the base node.

## Base Node

The base node uses another nRF52840 board and remains connected to the PC by USB.

The base node will:

- advertise as the upload destination,
- receive collected records from the mule over BLE,
- acknowledge successful upload,
- forward records to the PC dashboard over USB serial,
- optionally trigger a local status output.

## Actuator / Status Output

The project will include a simple actuator or status output, such as an LED, buzzer, speaker, or display.

| System State | Output Example |
|---|---|
| Data collected successfully | Green LED or short beep |
| Upload completed | LED blink or dashboard message |
| Poor condition detected | Warning sound or red LED |
| Stale data detected | Warning indicator |
| BLE transfer error | Error blink pattern |

## Backup Hardware Plan

If Thingy:52 sensor integration becomes difficult, the backup plan is to use available temperature, humidity, and pressure sensor modules connected to an nRF board. The overall data muling architecture would remain unchanged.