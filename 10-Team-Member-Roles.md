# Team Member Roles

## Team Members
| Member | Main Responsibility |
|---|---|
| You Lu | BLE mesh communication, mobile node, base node, Kalman filter, system integration |
| Jing Wong | Fixed sensor node firmware, dashboard, documentation |

## You Lu
You Lu is responsible for the BLE mesh communication protocol and the nRF52840 firmware for the mobile node and base node. This includes BLE flooding protocol design, message deduplication, NUS relay between the mobile node and base node, JSON command handling, and system integration testing.

You Lu is also responsible for implementing the linear Kalman filter on the base node, fusing eCO2 and TVOC readings from all five sensor nodes, and driving the air quality classification and buzzer alert logic.

## Jing Wong
Jing Wong is responsible for fixed sensor node firmware on the Thingy:52, PC dashboard implementation, and project documentation. This includes command-driven sampling, BLE mesh flooding from sensor nodes, reading eCO2, TVOC, temperature, and humidity from the CCS811 and HTS221, and developing the PC dashboard to display per-node readings, Kalman filter outputs, and air quality classification.

Jing Wong will also contribute to project documentation, testing, and final presentation preparation.

## Shared Responsibilities
Both team members are responsible for:
- finalising system architecture,
- maintaining the project wiki,
- preparing the milestone presentation,
- testing the integrated system,
- preparing the final poster,
- rehearsing the final demonstration,
- documenting issues and solutions.

## Collaboration Plan
The team will use the Git repository and wiki to track:
- project documentation,
- firmware development,
- dashboard code,
- diagrams,
- progress updates,
- testing results.