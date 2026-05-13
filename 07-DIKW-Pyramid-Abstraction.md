Here's the fully rewritten section:

---

# DIKW Pyramid Abstraction

## DIKW Overview
The DIKW pyramid describes how raw data is transformed into useful decisions:
```text
Data → Information → Knowledge → Wisdom
```
This project follows that structure by collecting raw environmental sensor readings, processing and fusing them using a linear Kalman filter, classifying air quality, and presenting actionable outputs to the user.

## DIKW Mapping
| DIKW Layer | Project Mapping |
|---|---|
| Data | Raw eCO2, TVOC, temperature, humidity readings from each sensor node |
| Information | Per-node readings with node ID, message ID, and timestamp |
| Knowledge | Kalman filter fused estimates of eCO2 and TVOC; air quality classification |
| Wisdom | Buzzer alert and dashboard warning to support environmental monitoring decisions |

## Data Layer
The data layer consists of raw sensor readings collected by the fixed sensor nodes and flooded through the BLE mesh to the base node.

Examples:
```text
eco2       = 812 ppm
tvoc       = 143 ppb
temperature = 24.3 °C
humidity   = 58.2 %
node_id    = NODE_1
message_id = 42
timestamp  = 120 s
```

## Information Layer
The information layer adds context to the raw data. Each sensor record arriving at the base node carries:
- which node collected the reading,
- when the reading was taken,
- a message ID to identify and discard duplicate records propagated through the mesh.

This allows the base node to maintain a structured view of current conditions across all five nodes.

## Knowledge Layer
The knowledge layer interprets the information using the linear Kalman filter running on the base node.

Two independent filters fuse readings from all five nodes:
- one filter produces a refined building-wide eCO2 estimate,
- one filter produces a refined building-wide TVOC estimate.

Each estimate is compared against fixed thresholds to produce a classification:

| Sensor | Good | Warning | Poor |
|---|---|---|---|
| eCO2 | < 1000 ppm | 1000–2000 ppm | > 2000 ppm |
| TVOC | < 220 ppb | 220–660 ppb | > 660 ppb |

## Wisdom Layer
The wisdom layer converts the classification into actionable outputs:
- if either eCO2 or TVOC is classified as Poor, the base node triggers the buzzer and raises an alert to the PC dashboard,
- Warning conditions are reported to the dashboard for the operator to monitor,
- the PC dashboard displays the fused estimates, per-node readings, and current classification to support ongoing monitoring decisions.

## DIKW Scenario Example
Five sensor nodes distributed across a building floor begin sampling following a `CMD_MEASURE` command. eCO2 readings from all five nodes are flooded through the BLE mesh and received by the mobile node, which relays them to the base node over NUS. The base node runs the Kalman filter, fusing all five readings into a single building-wide eCO2 estimate. The estimate rises above 2000 ppm, triggering a Poor classification. The base node activates the buzzer and sends an alert to the PC dashboard, prompting the operator to investigate ventilation in the monitored space.

This converts raw eCO2 readings from five distributed nodes into a single actionable monitoring output.