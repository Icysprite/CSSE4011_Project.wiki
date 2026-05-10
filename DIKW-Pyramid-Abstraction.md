# DIKW Pyramid Abstraction

## DIKW Overview

The DIKW pyramid describes how raw data is transformed into useful decisions:

```text
Data → Information → Knowledge → Wisdom
```

This project follows that structure by collecting raw environmental data, processing it, classifying room condition, and presenting useful outputs to the user.

## DIKW Mapping

| DIKW Layer | Project Mapping |
|---|---|
| Data | Raw temperature, humidity, pressure, air-quality/gas reading, battery level, timestamp, BLE status |
| Information | Filtered readings, node ID, record ID, data age, collection status, upload status |
| Knowledge | Environmental condition score and room classification |
| Wisdom | Dashboard warnings and actuator/status output to support monitoring decisions |

## Data Layer

The data layer consists of raw sensor readings collected by the fixed sensor nodes.

Examples:

```text
temperature = 24.3 °C
humidity = 58.2 %
pressure = 1012.6 hPa
record_id = 15
timestamp = 120 s
```

## Information Layer

The information layer adds context to the raw data.

Examples:

- Which node collected the data
- When the data was collected
- Whether the data has been uploaded
- How old the record is
- Whether the node is active or stale

## Knowledge Layer

The knowledge layer interprets the information using analysis algorithms.

Examples:

- Room condition is Good
- Room condition is Warning
- Room condition is Poor
- Data is stale and should not be trusted as current
- Humidity trend may indicate comfort or mould-risk concern

## Wisdom Layer

The wisdom layer provides useful outputs for decision-making.

Examples:

- Dashboard warning for poor environmental condition
- Status output from LED, buzzer, or display
- Identification of nodes that require collection
- Indication of stale or missing data
- Support for deciding whether an area needs further inspection

## DIKW Scenario Example

A fixed sensor node records high humidity. The mobile mule later collects this record and uploads it to the base node. The dashboard filters the reading, calculates a condition score, and classifies the room as Warning. The system then displays a warning and may trigger a status indicator.

This converts raw humidity data into an actionable monitoring output.