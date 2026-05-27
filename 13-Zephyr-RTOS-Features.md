Here's the full updated section:

---

# Zephyr RTOS Features

## Zephyr Usage
The embedded nodes in this project use Zephyr RTOS for sensor sampling, BLE communication, scheduling, and system integration. The following advanced Zephyr libraries and kernel features are used.

## Planned Zephyr Features

| Zephyr Feature | Use in Project |
|---|---|
| Bluetooth LE stack | BLE mesh flooding between sensor nodes; passive BLE advertisement receive on mobile node |
| Nordic UART Service (NUS) | Permanent bidirectional BLE link between mobile node and base node; relays sensor records upstream and commands downstream |
| Zephyr threading (`k_thread`) | Two threads per node — a sampling/application thread and a BLE thread — running concurrently |
| `k_sleep` | Used in the sampling thread to sleep between sensor reads, and to sleep between listen windows when idle |
| `k_sem` | Used on sensor nodes to signal the sampling thread to start or stop when `CMD_MEASURE` or `CMD_SLEEP` is received by the BLE thread |
| `k_msgq` | Used on the mobile node and base node to pass received sensor records from the BLE/NUS thread to the application thread |
| Power Management (`CONFIG_PM`) | Drops sensor nodes into a low-power state when both threads are idle, between wake cycles |
| Sensor API | Reads eCO2 and TVOC from the CCS811 and temperature and humidity from the HTS221 on Thingy:52 sensor nodes |
| GPIO driver | Controls the buzzer on the base node, triggered when the Kalman filter output exceeds the Poor classification threshold for eCO2 or TVOC |
| UART / USB serial | Forwards sensor records and Kalman filter outputs from the base node to the PC dashboard; receives JSON commands from the PC |
| Logging subsystem | Used across all node types to debug BLE state, flooding behaviour, Kalman filter state, and sensor readings during development |
| Watchdog (`wdt0`) | All three node types — resets the device if any thread hangs or the system becomes unresponsive within the timeout period |

## Bluetooth LE and NUS
Zephyr's BLE stack is used across all three node types. Sensor nodes use BLE to flood sensor records and commands through the mesh. The mobile node passively listens for flooded advertisements and maintains a permanent NUS connection to the base node. NUS provides a reliable bidirectional UART-like channel over BLE, used to relay sensor data upstream and commands downstream without repeated connection overhead.

## Threading Model
Each node runs two concurrent Zephyr threads:

**Sensor nodes (Thingy:52):**
- Sampling thread — wakes via `k_sleep`, reads eCO2, TVOC, temperature, and humidity, constructs a record with a message ID, floods it into the mesh, then sleeps until the next sampling interval. Waits on `k_sem` for `CMD_MEASURE` before starting, and stops when signalled by `k_sem` on `CMD_SLEEP`.
- BLE thread — listens for flooded records from neighbouring nodes and rebroadcasts them. Signals the sampling thread via `k_sem` when `CMD_MEASURE` or `CMD_SLEEP` is received.

**Mobile node (nRF52840):**
- BLE thread — passively receives flooded mesh advertisements and passes records to the application thread via `k_msgq`.
- Application thread — receives records from `k_msgq`, deduplicates by message ID, and forwards to base node over NUS. Receives commands from base node over NUS and floods them into the mesh.

**Base node (nRF52840):**
- NUS thread — receives sensor records from mobile node over NUS and passes them to the application thread via `k_msgq`. Receives JSON commands from PC over USB serial and relays them to the mobile node.
- Application thread — receives records from `k_msgq`, runs Kalman filter update step for eCO2 and TVOC at end of each sniff window, classifies air quality, triggers buzzer via GPIO if Poor threshold is crossed, and forwards results to PC over USB serial.

## Sleep and Wake
Sensor nodes use `k_sleep` in the sampling thread to sleep between sensor reads during the measuring cycle. When idle — waiting for `CMD_MEASURE` — the node sleeps between listen windows via `k_sleep`. Zephyr's power management subsystem (`CONFIG_PM=y`) drops the nRF52832 into an appropriate low-power hardware state when both threads are idle, extending battery life.

## Kalman Filter
The base node runs two independent linear Kalman filters in the application thread — one for eCO2 and one for TVOC. The filters are updated once per sniff window after an end-of-window marker is received from the mobile node, producing a refined building-wide estimate that drives the air quality classification and buzzer alert logic.

## Watchdog Timer
All three node types — Thingy:52 sensor nodes, mobile node, and base node — implement a hardware watchdog timer using Zephyr's watchdog driver API (`CONFIG_WATCHDOG=y`). A dedicated low-priority feed thread calls `wdt_feed()` periodically. If any thread hangs and prevents the feed thread from running within the timeout period, the watchdog resets the device automatically.