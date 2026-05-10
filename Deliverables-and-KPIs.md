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
8. Final demo and project documentation

## KPI Table

| Deliverable | KPI |
|---|---|
| Fixed sensor node sampling | Each fixed node records environmental data at a configurable interval |
| Local data buffering | Each fixed node stores at least 20 records before collection |
| BLE node discovery | Mule detects at least two fixed sensor nodes through BLE advertisements |
| Sensor-to-mule transfer | Mule successfully downloads records from fixed nodes over BLE |
| Mule-to-base upload | Mule uploads collected records to the base node over BLE |
| Acknowledgement protocol | Transfers include acknowledgement to reduce duplicate or lost records |
| Dashboard visualisation | Dashboard displays latest readings, node ID, data age, and condition state |
| Data analysis algorithm | Dashboard classifies condition as Good, Warning, Poor, or Stale Data |
| Power-aware operation | Fixed nodes use periodic sampling and batch transfer rather than continuous streaming |
| Final system integration | Complete sensor-to-dashboard pipeline works in at least 8 out of 10 test runs |

## Performance Targets

| Metric | Target |
|---|---|
| Sensor sampling interval | Configurable, demo target around 10 seconds |
| Sensor node buffer size | At least 20 records |
| BLE collection success rate | At least 80% in controlled tests |
| Mule-to-base upload success rate | At least 90% in controlled tests |
| Dashboard update delay | Less than 2 seconds after base receives upload |
| Data freshness display | Dashboard shows age of each record |
| Condition classification | Good / Warning / Poor / Stale Data |
| Actuator response | Status output changes within 1 second of warning state |

## Minimum Successful Demo

The minimum successful demo should show:

```text
Fixed sensor node creates records
→ mule collects records over BLE
→ mule uploads records to base over BLE
→ base forwards records to dashboard
→ dashboard displays readings and condition result
```

## Stretch Goals

Possible stretch goals include:

- battery voltage reporting,
- collection priority algorithm,
- historical trend plots,
- multiple dashboard views,
- more than two fixed sensor nodes,
- improved BLE reliability and retry handling.