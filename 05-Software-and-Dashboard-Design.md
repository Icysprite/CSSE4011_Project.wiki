# Software and Dashboard Design

## Software Overview

The software is divided into four main parts:

1. Fixed sensor node firmware
2. Mobile mule firmware
3. Base node firmware
4. PC dashboard software

## Fixed Sensor Node Firmware

The fixed sensor node firmware will run on the Thingy:52 boards.

Main tasks:

```text
Initialise Zephyr
Initialise sensors
Initialise BLE
Start periodic sampling timer
Read sensor values
Create sensor record
Store record in local buffer
Advertise node status
Accept mule connection
Transfer stored records
Receive acknowledgement
Return to low-duty-cycle operation
```

## Mobile Mule Firmware

The mobile mule firmware will run on an nRF52840 board.

Main tasks:

```text
Initialise Zephyr
Initialise BLE central role
Scan for fixed sensor node advertisements
Filter known sensor node IDs
Connect to selected sensor node
Request stored records
Save received records
Disconnect from sensor node
Scan for base node
Connect to base node
Upload collected records
Clear uploaded records after acknowledgement
```

## Base Node Firmware

The base node firmware will run on another nRF52840 board.

Main tasks:

```text
Initialise Zephyr
Initialise BLE peripheral role
Advertise as base node
Accept mule connection
Receive uploaded records
Send acknowledgement
Forward records to PC using USB serial
Trigger local status output if required
```

## Dashboard Software

The dashboard will run on a PC and receive records from the base node over USB serial.

The dashboard will display:

- latest readings from each fixed sensor node,
- historical trends,
- node ID,
- data age,
- collection status,
- upload status,
- environmental condition classification,
- system event log.

## Dashboard Data Format

The base node may send data to the dashboard using JSON or CSV.

Example JSON:

```json
{
  "node_id": "NODE_A",
  "record_id": 15,
  "timestamp_s": 120,
  "temperature_c": 24.3,
  "humidity_percent": 58.2,
  "pressure_hpa": 1012.6,
  "condition": "Good",
  "data_age_s": 12
}
```

## Dashboard Output Example

| Node | Temperature | Humidity | Pressure | Condition | Data Age |
|---|---:|---:|---:|---|---:|
| NODE_A | 24.3 °C | 58.2 % | 1012.6 hPa | Good | 12 s |
| NODE_B | 27.8 °C | 72.5 % | 1011.9 hPa | Warning | 18 s |

## Dashboard Backup Plan

If a full graphical dashboard is not completed in time, the backup dashboard will be a Python serial monitor that:

- reads records from the base node,
- prints formatted data,
- stores data into CSV,
- displays simple plots or tables.