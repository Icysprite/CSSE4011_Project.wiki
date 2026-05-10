# Data Analysis and Algorithm Scheme

## Algorithm Overview

The project uses data fusion and scoring to convert raw environmental readings into a higher-level room condition result.

Raw sensor readings include:

- temperature,
- humidity,
- pressure,
- air quality / gas reading, if available,
- battery level,
- timestamp.

These values are filtered, normalised, and combined into a condition score.

## Sensor Filtering

Sensor readings can fluctuate due to noise or short-term variation. A simple exponential smoothing filter can be applied:

```text
filtered_value = alpha × new_value + (1 - alpha) × previous_filtered_value
```

This reduces noise before the dashboard performs analysis.

## Environmental Condition Score

The dashboard calculates a fused environmental risk score using multiple sensor inputs.

Example model:

```text
risk_score =
    0.35 × humidity_risk +
    0.30 × temperature_risk +
    0.25 × air_quality_risk +
    0.10 × pressure_anomaly_risk
```

If air-quality or gas data is unavailable, the score can be adjusted to use temperature, humidity, and pressure only.

## Condition Classification

| Risk Score | Classification |
|---|---|
| 0.00 – 0.45 | Good |
| 0.45 – 0.75 | Warning |
| 0.75 – 1.00 | Poor |
| Data too old | Stale Data |

## Data Freshness Algorithm

Because the project uses data muling, data may not always be real-time. The dashboard therefore tracks data freshness.

```text
data_age = current_time - record_timestamp
```

If the data age exceeds a threshold, the dashboard marks the node as stale.

| Data Age | Status |
|---:|---|
| 0–60 s | Fresh |
| 60–300 s | Acceptable |
| >300 s | Stale |

## Mule Collection Priority Algorithm

The mobile mule can prioritise which sensor node to collect from first. This makes the data muling behaviour more intelligent.

Example:

```text
collection_priority =
    0.40 × data_age_score +
    0.25 × stored_record_score +
    0.20 × previous_risk_score +
    0.10 × battery_low_score +
    0.05 × rssi_score
```

| Factor | Reason |
|---|---|
| Data age | Older data should be collected sooner |
| Stored record count | Nodes with more buffered records have higher priority |
| Previous risk score | Higher-risk areas should be checked earlier |
| Battery level | Low-battery nodes may need urgent collection |
| BLE RSSI | Stronger signal may indicate easier connection |

## Why This Satisfies the Algorithm Requirement

The project does not only transmit data. It also:

- filters sensor readings,
- fuses multiple environmental inputs,
- classifies room condition,
- tracks data freshness,
- prioritises mule collection.

This provides a non-trivial algorithmic component beyond basic BLE communication.