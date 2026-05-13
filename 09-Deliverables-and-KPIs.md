# Deliverables and KPIs

## Deliverables

The project will deliver:

1. Fixed sensor node firmware
2. Mobile mule firmware
3. Base node firmware
4. BLE data muling communication protocol
5. PC dashboard
6. Environmental condition scoring algorithm
7. Status output or actuator response

## KPI Table

| Deliverable | KPI |
|---|---|
| Fixed sensor node sampling | Each fixed node reads environmental data at a configurable interval |
| BLE node discovery | Mule detects all fixed sensor nodes through BLE advertisements |
| Sensor-to-mule transfer | Mule successfully downloads records from fixed nodes over BLE |
| Mule-to-base upload | Mule uploads collected records to the base node over BLE |
| Acknowledgement protocol | Transfers include acknowledgement to reduce duplicate or lost records |
| Dashboard visualisation | Dashboard displays latest readings, node ID and condition state |
| Data analysis algorithm | Dashboard classifies condition as Good, Warning or Pool |
| Power-aware operation | Fixed nodes use periodic sampling rather than continuous streaming |
| Actuator response | Status output changes correctly when in warning state |


## Minimum Successful Demo

The minimum successful demo should show:

```text
Fixed sensor node creates records
→ mule collects records over BLE
→ mule uploads records to base over BLE
→ base forwards records to dashboard
→ dashboard displays readings and condition result
```