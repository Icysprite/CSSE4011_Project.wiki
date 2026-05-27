Here's the full updated section:

---

# Data Analysis and Algorithm Scheme

## Algorithm Overview
The project uses a linear Kalman filter to fuse raw sensor readings from all five nodes into a refined building-wide air quality estimate. Two independent Kalman filters run on the base node — one for eCO2 and one for TVOC. The output of each filter is compared against a threshold to classify air quality and trigger alerts.

The filters are updated once per sniff window — after all node records for that window have been received and an end-of-window marker has been sent by the mobile node. This ensures the Kalman estimate reflects a complete snapshot of the environment rather than a partial update.

## Linear Kalman Filter

The Kalman filter treats the true air quality level (eCO2 or TVOC) as a hidden scalar state that evolves slowly over time. Each of the five sensor nodes provides an independent noisy measurement of this hidden state.

**Process model:**
```text
x_k = x_(k-1) + w_k
```
Where:
- `x_k` is the estimated true air quality at time k
- `w_k` is process noise, modelling slow drift in air quality (Gaussian, zero mean, covariance Q)

**Measurement model:**
```text
z_k = x_k + v_k
```
Where:
- `z_k` is the sensor reading from a node
- `v_k` is measurement noise from the CCS811 sensor (Gaussian, zero mean, covariance R)

**Filter steps:**

Predict:
```text
x̂_k|k-1 = x̂_(k-1)
P_k|k-1  = P_(k-1) + Q
```

Update (applied once per node reading):
```text
K_k = P_k|k-1 / (P_k|k-1 + R)
x̂_k = x̂_k|k-1 + K_k × (z_k - x̂_k|k-1)
P_k = (1 - K_k) × P_k|k-1
```

Where:
- `K_k` is the Kalman gain — scales how much each new measurement corrects the estimate. `K` close to 1 trusts the measurement more; `K` close to 0 trusts the prediction more
- `P` is the error covariance — reflects uncertainty in the current estimate. Grows by `Q` each predict step and shrinks after each update
- `Q` is the process noise covariance — reflects how much the true air quality can drift between updates
- `R` is the measurement noise covariance — reflects how noisy the CCS811 sensor readings are

The update step is applied sequentially for each node record received during the sniff window. After all nodes have updated the filter, the final estimate is used for classification.

## Parameter Settings

The Kalman filter parameters are defined in `air_quality.c`:

| Parameter | Symbol | Value | Description |
|---|---|---|---|
| `ECO2_Q` | Q | `5.0` | eCO2 process noise — higher value makes filter respond faster to changes |
| `ECO2_R` | R | `10.0` | eCO2 measurement noise |
| `ECO2_INITIAL` | x₀ | `400.0` ppm | Initial eCO2 estimate — set to typical outdoor CO2 baseline |
| `TVOC_Q` | Q | `0.5` | TVOC process noise |
| `TVOC_R` | R | `5.0` | TVOC measurement noise |
| `TVOC_INITIAL` | x₀ | `0.0` ppb | Initial TVOC estimate |
| Initial `P` | P₀ | `1.0` | Initial error covariance — small value reflecting moderate initial confidence |

**Tuning guidance:**
- Increasing `Q` relative to `R` makes the Kalman gain `K` larger — the filter tracks changes faster but is more sensitive to sensor noise
- Increasing `R` relative to `Q` makes `K` smaller — the filter is smoother but responds more slowly to real changes
- `ECO2_INITIAL` is set to 400 ppm — typical outdoor CO2 baseline. In indoor deployments the filter will take several measurement cycles to converge to the actual indoor level. For faster convergence, increase `ECO2_INITIAL` to match the expected indoor baseline (typically 600–800 ppm)

## Condition Classification

The Kalman filter output for each sensor type is compared against fixed thresholds to classify air quality:

**eCO2 classification:**
| eCO2 Estimate (ppm) | Classification |
|---|---|
| < 1000 | Good |
| 1000 – 2000 | Warning |
| > 2000 | Poor |

**TVOC classification:**
| TVOC Estimate (ppb) | Classification |
|---|---|
| < 220 | Good |
| 220 – 660 | Warning |
| > 660 | Poor |

Classification thresholds are defined in `air_quality.c`:

```c
#define ECO2_WARNING_PPM   1000
#define ECO2_POOR_PPM      2000
#define TVOC_WARNING_PPB   220
#define TVOC_POOR_PPB      660
```

If either eCO2 or TVOC is classified as Poor, the base node triggers the buzzer and raises an alert to the PC dashboard. Warning conditions are reported to the dashboard but do not trigger the buzzer. The buzzer stops automatically when both eCO2 and TVOC return to Warning or Good.