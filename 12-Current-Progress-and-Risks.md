# Current Progress

## Current Progress

- Project topic selected: BLE mesh sensing for environmental and air quality evaluation.
- Short title selected: Black-Valetudo.
- Main architecture selected: fixed sensor mesh nodes, mobile node, base node, PC dashboard.
- Planned fixed sensor nodes: Thingy:52 boards.
- Planned mobile node: nRF52840 board.
- Planned base node: nRF52840 board.
- Wireless protocol selected: Bluetooth Low Energy mesh flooding.
- Communication link selected: Nordic UART Service (NUS) between mobile node and base node.
- Dashboard approach selected: PC dashboard receiving data from base node over USB serial (Grafana, InfluxDB).
- Main algorithm selected: linear Kalman filter fusing eCO2 and TVOC readings across all sensor nodes.
- Wiki structure created.

## Remaining Work

| Task | Status |
|---|---|
| Confirm available hardware | In progress |
| Set up Thingy:52 development environment | Not started |
| Read eCO2, TVOC, temperature, and humidity from Thingy:52 | Not started |
| Implement command-driven sampling on sensor nodes | Not started |
| Implement BLE mesh flooding on sensor nodes | Not started |
| Implement message deduplication on mobile node | Not started |
| Implement NUS relay on mobile node | Not started |
| Implement NUS bridge and JSON command handling on base node | Not started |
| Implement linear Kalman filter on base node | Not started |
| Implement air quality classification and buzzer alert | Not started |
| Implement base-to-dashboard serial output | Not started |
| Implement dashboard visualisation | Not started |
| Test full system pipeline | Not started |

## Testing Plan

| Test | Expected Result |
|---|---|
| Sensor read test | Sensor node reads valid eCO2, TVOC, temperature, and humidity from CCS811 and HTS221 |
| Command propagation test | `CMD_MEASURE` issued from PC propagates through mesh and is received by all nodes |
| ACK test | All nodes send `CMD_ACK` back through mesh to base node |
| Flooding test | Sensor records propagate hop-by-hop across all five nodes and reach the mobile node |
| Deduplication test | Mobile node discards already-seen records based on message ID |
| NUS relay test | Mobile node successfully forwards received records to base node over NUS |
| Base serial test | Base node forwards records to PC dashboard over USB serial |
| Kalman filter test | Base node produces valid fused eCO2 and TVOC estimates from five node readings |
| Classification test | System correctly classifies air quality as Good, Warning, or Poor |
| Buzzer test | Buzzer triggers when eCO2 or TVOC classification reaches Poor |
| Full pipeline test | Sensor data flows from mesh through mobile node, base node, to dashboard with correct classification |

## Success Criteria

The project is successful if the team can demonstrate a complete end-to-end pipeline:

```text
PC issues CMD_MEASURE
→ command floods through mesh
→ sensor nodes acknowledge and begin sampling
→ sensor records flood through mesh
→ mobile node receives and relays over NUS
→ base node forwards to PC dashboard
→ Kalman filter produces fused estimate
→ dashboard displays readings and classification
→ buzzer triggers if Poor threshold crossed
```

The final demo should show all five sensor nodes, the mobile node, the base node, dashboard output, and a clear air quality classification result.