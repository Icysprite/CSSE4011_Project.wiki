# Project Overview and Scenario

## Project Description

**Black-Valetudo** is a BLE-based data muling system designed for air quality evaluation in Building 78 at UQ.

The system deploys five Thingy 52 platforms as fixed-position sensors in the building. The sensors operate in an energy efficient mode and periodically collects and stores air quality data locally. The muling node synchronises the air quality data when it's close to the sensors using BLE protocal and uploads the data to the base node when it's nearby. The base node process the raw data into an air quality rating and reflects summarised results on the dashboard.

## User Scenario

In Building 78, fixed sensor nodes may be placed in different rooms or indoor areas to monitor environmental conditions. These nodes may be battery powered and may not always have reliable direct communication with a base station.

A user or technician carries the mobile mule through the building. As the mule passes near each fixed sensor node, it automatically discovers the node, connects over BLE, retrieves stored records, and saves the data locally.

When the mule returns to the base node, it uploads all collected records. The dashboard then displays environmental readings and analysis results.

## Motivation

This system is useful when:

- Fixed sensor nodes are battery powered.
- Continuous wireless transmission is not desired.
- Direct communication between every sensor node and the base station is unreliable.
- Periodic batch collection is acceptable.
- The system needs to reduce radio usage and support low-power sensing.

## Main Concept

The core data muling concept is:

```text
store → carry → forward
```

Fixed sensor nodes store data locally.

The mobile mule carries the data between sensor nodes and the base node.

The base node forwards the collected data to the dashboard.

## Project Objectives

The project aims to:

1. Develop fixed BLE sensor nodes that collect and buffer environmental readings.
2. Develop a mobile BLE mule that discovers sensor nodes and retrieves stored records.
3. Develop a BLE base node that receives uploaded data from the mule.
4. Forward received data from the base node to a PC dashboard.
5. Analyse collected readings using an environmental condition scoring algorithm.
6. Demonstrate a power-aware embedded sensing approach using periodic sampling and batch data transfer.

## Expected Final Outcome

The final system should demonstrate the following complete pipeline:

```text
Sensor reading
→ local buffering
→ BLE collection by mobile mule
→ BLE upload to base node
→ USB serial transfer to PC
→ dashboard visualisation
→ environmental condition classification
```