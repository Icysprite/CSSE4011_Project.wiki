# Project Overview and Scenario

## Project Description

Black-Valetudo is an embedded data muling system for environmental and air quality evaluation in Building 78. The system uses fixed sensor nodes to collect environmental readings such as temperature, humidity, pressure, and available air-quality/gas sensor data. Instead of continuously sending data to a base station, each fixed node stores records locally.

A mobile BLE mule node is then carried through the area. When it comes close to a fixed sensor node, it discovers the node, connects over BLE, downloads stored records, and stores them locally. The mule later connects to a BLE base node and uploads all collected data. The base node forwards the received data to a PC dashboard.

## User Scenario

In a building environment, fixed sensor nodes may be placed in rooms, labs, corridors, or other indoor locations. These nodes may be battery powered and may not always have a reliable direct connection to a central base station. Instead of requiring continuous transmission, a mobile data mule periodically visits the area and collects stored data from each node.

This is useful when:

- Sensor nodes need to save power.
- Wireless range to the base station is limited.
- Continuous real-time updates are not required.
- Data can be collected periodically in batches.
- A portable collector can gather data during routine movement through the building.

## Main Concept

The key concept is:

```text
store → carry → forward
Fixed sensor nodes store records.
The mobile mule carries records between fixed nodes and base node.
The base node forwards the final data to a dashboard.