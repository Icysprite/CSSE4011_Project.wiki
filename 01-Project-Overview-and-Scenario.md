# Project Overview and Scenario

## Project Description

**Black-Valetudo** is a BLE mesh sensing system designed for air quality evaluation in sparse indoor environments such as libraries. The system deploys five Thingy 52 platforms as fixed-position sensor nodes distributed across a monitored space. Nodes operate in an energy-efficient mode, periodically waking via RTC interrupt to sample environmental conditions and participating in a BLE flooding protocol to propagate data across the mesh.

A mobile nRF52840 node passively receives flooded data from whichever mesh nodes are in range and maintains a permanent Nordic UART Service (NUS) connection to a fixed base node. The base node communicates with a PC over USB serial, which handles database upload and dashboard rendering. A buzzer connected to the base node provides a local alert when air quality readings cross a poor threshold. The PC also issues commands back into the system via the same serial link using JSON.

## User Scenario

In a sparse indoor space such as a library, fixed sensor nodes are placed in different rooms or open areas to monitor environmental conditions. Nodes are battery powered and are not in continuous radio contact with each other or the base station — the mesh topology and flooding protocol bridge these gaps.

As foot traffic patterns change throughout the day, the PC operator (or an automated system) issues commands via JSON over serial. These commands propagate from the base node through the NUS link to the mobile node, which rebroadcasts them into the BLE mesh. Sensor nodes wake on their RTC schedule, listen for a command from the network, acknowledge receipt, and begin or pause sampling accordingly.

The mobile node passively receives all flooded sensor readings and relayed data from nearby nodes and pipes them continuously to the base node over NUS. The base node forwards this to the PC, which processes readings and updates the dashboard.

## Motivation

This system is useful when:
- Fixed sensor nodes are battery powered and radio-always-on is not viable.
- The monitored space is too large or sparse for all nodes to reach a central point directly.
- Continuous per-node wireless transmission to a base station is undesirable.
- Periodic batch collection and mesh-relayed delivery is acceptable.
- Environmental monitoring should adapt to occupancy — reducing sensing activity during low-traffic periods.
- Integration with building systems such as HVAC is a future consideration.

## Main Concept

The core operating principle combines BLE flooding with adaptive power management:

```
wake (RTC interrupt)
→ listen window (scan for network command)
→ ACK propagates back to central node via flooding
→ measure on confirmation
→ flood readings across mesh
→ mobile node receives passively
→ forward to base node via NUS
→ serial to PC
```

Each sensor node stores nothing long-term — it measures, floods, and returns to sleep. Data reaches the mobile node by propagating hop-by-hop through whichever nodes are currently awake and in range of each other.

## Project Objectives

The project aims to:

1. Develop fixed BLE sensor nodes (Thingy 52) that sample environmental conditions and participate in a BLE flooding protocol.
2. Implement an RTC-driven adaptive power management scheme where nodes periodically wake, listen for network commands, and acknowledge synchronisation back to the central node via the mesh.
3. Develop a mobile nRF52840 node that passively receives flooded mesh data and maintains a permanent NUS connection to the base node.
4. Develop a fixed nRF52840 base node that bridges the NUS link to a PC over USB serial and relays JSON commands from the PC back into the mesh.
5. Forward received sensor data from the base node to a PC dashboard backed by a database.
6. Analyse collected readings using an environmental condition scoring algorithm, with potential for HVAC integration.
7. Demonstrate a power-aware embedded sensing approach using occupancy-adaptive sampling and mesh-propagated batch delivery.
8. Provide a local alert mechanism via a buzzer connected to the base node, triggered when environmental condition scoring indicates poor air quality.

## Expected Final Outcome

The final system should demonstrate the following complete pipeline:

```
PC issues JSON command (e.g. start measuring)
→ base node receives over serial
→ relayed to mobile node over NUS
→ mobile node floods command into mesh
→ sensor nodes wake on RTC, receive command, ACK back via flooding
→ base node confirms all registered nodes acknowledged
  (alert raised and management acknowledged for any missing nodes)
→ nodes sample air quality
→ readings flooded across mesh
→ mobile node passively receives
→ forwarded to base node over NUS
→ serial transfer to PC
→ database storage and dashboard visualisation
→ environmental condition classification
→ environmental condition classification
→ buzzer alert triggered at base node if air quality threshold exceeded
```