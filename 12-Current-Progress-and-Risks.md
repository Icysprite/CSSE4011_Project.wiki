# Current Progress and Risks

## Current Progress

- Project topic selected: BLE data muling for environmental and air quality evaluation.
- Short title selected: Black-Valetudo.
- Main architecture selected: fixed sensor nodes, mobile mule, base node, PC dashboard.
- Planned fixed sensor nodes: Thingy:52 boards.
- Planned mobile mule: nRF52840 board.
- Planned base node: nRF52840 board.
- Wireless protocol selected: Bluetooth Low Energy.
- Dashboard approach selected: PC dashboard receiving data from base node over USB serial (Grafana, Influxdb).
- Main algorithm selected: environmental condition scoring using data fusion.
- Wiki structure created.

## Remaining Work

| Task | Status |
|---|---|
| Confirm available hardware | In progress |
| Set up Thingy:52 development environment | Not started |
| Read sensor data from Thingy:52 | Not started |
| Implement fixed node local record buffer | Not started |
| Implement BLE advertisement from fixed node | Not started |
| Implement mule BLE scanning | Not started |
| Implement sensor-to-mule data transfer | Not started |
| Implement mule-to-base upload | Not started |
| Implement base-to-dashboard serial output | Not started |
| Implement dashboard visualisation | Not started |
| Implement condition scoring algorithm | Not started |
| Test full system pipeline | Not started |

## Technical Risks

| Risk | Impact | Mitigation |
|---|---|---|
| Thingy:52 programming setup is unavailable | Fixed sensor node development delayed | Ask course staff for programmer/debugger setup early |
| Thingy:52 sensor drivers are difficult to use | Sensor readings delayed | Use available temperature/humidity/pressure sensor with nRF board as backup |
| BLE connection is unstable | Data transfer unreliable | Start with simple advertisement-based data transfer, then add GATT transfer |
| Record transfer protocol becomes too complex | Delayed integration | Use fixed-size records and simple ACK messages first |
| Dashboard takes too long | Final visualisation weakened | Use serial logging and simple Python plots as backup |
| Battery operation is unreliable | Demo risk | Use USB power during demo and describe battery-backed deployment |
| Air-quality sensor data is unavailable | Project title may be too strong | Frame analysis as environmental comfort if only temperature/humidity/pressure are available |

## Backup Plans

### Backup 1: Advertisement-Based Collection

If BLE GATT transfer takes too long, fixed nodes can broadcast compact sensor summaries inside BLE advertisements. The mule can scan and store these summaries.

### Backup 2: USB-Powered Demo

If battery operation is unreliable, fixed nodes can be USB-powered during the demo. The system design still supports battery-backed deployment.

### Backup 3: Simplified Dashboard

If a full graphical dashboard is not ready, use a Python serial monitor that prints records, stores them in CSV, and displays simple plots.

### Backup 4: Environmental Comfort Instead of Air Quality

If air-quality or gas readings are unavailable, the project can be presented as environmental comfort monitoring using temperature, humidity, and pressure.

## Testing Plan

| Test | Expected Result |
|---|---|
| Sensor read test | Fixed node prints valid sensor readings |
| Buffer test | Fixed node stores multiple records locally |
| BLE discovery test | Mule detects fixed sensor nodes |
| BLE transfer test | Mule receives records from sensor node |
| ACK test | Sensor node marks records as delivered after acknowledgement |
| Mule upload test | Mule sends collected records to base node |
| Dashboard test | PC receives and displays records |
| Condition score test | Dashboard classifies readings correctly |
| Full pipeline test | Sensor data reaches dashboard through mule and base |

## Success Criteria

The project is successful if the team can demonstrate a complete data muling workflow:

```text
Fixed sensor node records data
→ mobile mule collects data over BLE
→ mobile mule uploads to base over BLE
→ base forwards data to dashboard
→ dashboard displays and analyses data
```

The final demo should show at least two fixed sensor nodes, a mobile mule, a base node, dashboard output, and a clear environmental condition result.