# Project Overview and Scenario

## Project Description

**Black-Valetudo** is a BLE-based data muling system designed for air quality evaluation in Building 78 at UQ.

The system deploys five Thingy 52 platforms as fixed-position sensors in the building. The sensors operate in an energy efficient mode and periodically collects and stores air quality data locally. The muling node synchronises the air quality data when it's close to the sensors using BLE protocal and uploads the data to the base node when it's nearby. The base node process the raw data into an air quality rating and reflects summarised results on the dashboard.

## Motivation

Being one of the most popular building among engineering students, building 78 holds classes for hundreds of students every day and remains as one of the most ideal place for after class studies. With the high occupancy, the air quality becomes a concern at the building as unfresh air could affect student's efficiency while studying. By showing the air quality online, students can understand what study enviroment they can expect at the building and decide if it's the place to go to. Building managers can also monitor the air quality level to decide if cleaning is required.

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

1. Develop fixed BLE sensor nodes that collect and store environmental readings.
2. Develop a mobile BLE mule that discovers sensor nodes and retrieves stored records.
3. Develop a BLE base node that receives uploaded data from the mule.
4. Forward received data from the base node to a PC dashboard.
5. Analyse collected readings using an environmental condition scoring algorithm.
6. Demonstrate a power-aware embedded sensing approach using periodic sampling and batch data transfer.

## Expected Final Outcome

The final system should demonstrate the following complete pipeline:

```text
Sensor reading
→ local sensing and storing
→ BLE collection by mobile mule
→ BLE upload to base node
→ USB serial transfer to PC
→ dashboard visualisation
→ environmental condition classification
```