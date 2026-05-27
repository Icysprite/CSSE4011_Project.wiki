# Deliverables and KPIs

## Deliverables
The project will deliver:
1. Fixed sensor node firmware (Thingy:52)
2. Mobile node firmware (nRF52840)
3. Base node firmware (nRF52840)
4. BLE mesh flooding communication protocol
5. PC dashboard
6. Linear Kalman filter for eCO2 and TVOC fusion
7. Air quality classification and buzzer alert
8. Blockchain ensures data integrity

## KPI Table
| Deliverable | KPI |
|---|---|
| Fixed sensor node sampling | Each sensor node samples eCO2, TVOC, temperature, and humidity at a configurable interval after receiving `CMD_MEASURE` |
| BLE mesh flooding | Sensor records propagate hop-by-hop across all five nodes and are received by the mobile node |
| Command propagation | `CMD_MEASURE` and `CMD_SLEEP` issued from the PC propagate through the mesh and are received by all nodes |
| Node acknowledgement | All five nodes send `CMD_ACK` back through the mesh to the base node upon receiving a command |
| Mobile node relay | Mobile node successfully receives flooded records and forwards them to the base node over a permanent NUS connection |
| Base node serial bridge | Base node forwards received records to the PC dashboard over USB serial |
| Kalman filter fusion | Base node fuses eCO2 and TVOC readings from all five nodes using independent linear Kalman filters |
| Air quality classification | System correctly classifies building-wide air quality as Good, Warning, or Poor based on Kalman filter output |
| Buzzer alert | Buzzer triggers on the base node when eCO2 or TVOC classification reaches Poor |
| Dashboard visualisation | Dashboard displays per-node readings, fused Kalman estimates, and current air quality classification |
| Power-aware operation | Sensor nodes enter low-power sleep between sampling cycles and when idle awaiting commands |

## Minimum Successful Demo
The minimum successful demo should show:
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