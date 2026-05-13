# Data Analysis and Algorithm Scheme

## Algorithm Overview
The project uses a linear Kalman filter to fuse raw sensor readings from all five nodes into a refined building-wide air quality estimate. Two independent Kalman filters run on the base node — one for eCO2 and one for TVOC. The output of each filter is compared against a threshold to classify air quality and trigger alerts.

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
- `K_k` is the Kalman gain
- `P` is the error covariance
- `Q` is the process noise covariance (tunable)
- `R` is the measurement noise covariance (tunable, per CCS811 characteristics)

The update step is applied independently for each of the five node readings received, sequentially updating the state estimate as each measurement arrives.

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

If either eCO2 or TVOC is classified as Poor, the base node triggers the buzzer and raises an alert to the PC dashboard. Warning conditions are reported to the dashboard but do not trigger the buzzer.