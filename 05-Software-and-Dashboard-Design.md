# Software and Dashboard Design

## Software Overview
The software is divided into four main parts:
1. Fixed sensor node firmware
2. Mobile node firmware
3. Base node firmware
4. PC dashboard software

## Fixed Sensor Node Firmware
The fixed sensor node firmware will run on the Thingy:52 boards.

Main tasks:
```text
Initialise Zephyr
Initialise sensors
Initialise BLE
Enter sleep
Wake after configured sleep interval
Open listen window
Receive command from mesh
Send CMD_ACK via mesh
Sample sensors
Create sensor record with message ID
Flood record into mesh
Rebroadcast records received from neighbours
Return to sleep
```

## Mobile Node Firmware
The mobile node firmware will run on an nRF52840 board.

Main tasks:
```text
Initialise Zephyr
Initialise BLE
Initialise NUS
Connect to base node over NUS
Passively listen for BLE mesh advertisements
Check message ID of received record
Discard if already seen
Forward new records to base node over NUS
Receive commands from base node over NUS
Flood commands into mesh
```

## Base Node Firmware
The base node firmware will run on an nRF52840 board.

Main tasks:
```text
Initialise Zephyr
Initialise NUS
Initialise USB serial
Connect to mobile node over NUS
Receive sensor records from mobile node
Forward records to PC over USB serial
Track CMD_ACKs against node registry
Raise alert to PC if node fails to acknowledge within timeout
Receive JSON commands from PC
Relay commands to mobile node over NUS
Trigger buzzer if air quality threshold crossed
```

## Dashboard Software
The dashboard will run on a PC and receive records from the base node over USB serial.

The dashboard will display:
- latest readings from each sensor node,
- historical trends,
- node ID,
- data age,
- environmental condition classification,
- system event log,
- node acknowledgement status.

## Dashboard Data Format
The base node sends data to the dashboard using JSON.

Example JSON:
```json
{
  "node_id": "NODE_1",
  "message_id": 42,
  "timestamp_s": 120,
  "temperature_c": 24.3,
  "humidity_percent": 58.2,
  "eco2_ppm": 812,
  "tvoc_ppb": 143,
  "condition": "Good"
}
```

## Dashboard Output Example
| Node | Temperature | Humidity | eCO2 | TVOC | Condition |
|---|---:|---:|---:|---:|---|
| NODE_1 | 24.3 °C | 58.2 % | 812 ppm | 143 ppb | Good |
| NODE_2 | 27.8 °C | 72.5 % | 1240 ppm | 310 ppb | Warning |
