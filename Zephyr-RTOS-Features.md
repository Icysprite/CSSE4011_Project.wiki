# Zephyr RTOS Features

## Zephyr Usage

The embedded nodes in this project use Zephyr RTOS for sensor sampling, BLE communication, data buffering, scheduling, and system integration.

## Planned Zephyr Features

| Zephyr Feature | Use in Project |
|---|---|
| Bluetooth LE stack | BLE advertising, scanning, connection, and data transfer |
| GATT service / characteristic | Custom record transfer between sensor nodes, mule, and base |
| `k_timer` | Periodic sensor sampling |
| `k_work_delayable` | Scheduled sensor reads and BLE tasks |
| `k_msgq` | Passing records or BLE events between callbacks and application logic |
| Mutex / semaphore | Protecting shared record buffers |
| Sensor API | Reading environmental sensors on fixed nodes |
| GPIO driver | LED, buzzer, or display status output |
| UART / USB serial | Forwarding base-node data to dashboard |
| Logging subsystem | Debugging BLE state, sensor readings, and transfer errors |
| Devicetree configuration | Configuring board peripherals and sensor interfaces |

## Bluetooth LE

BLE is used for:

- fixed node advertisements,
- mule scanning,
- mule-to-sensor connections,
- sensor record transfer,
- mule-to-base upload,
- acknowledgement messages.

## Timers and Delayed Work

The fixed sensor nodes will use timers or delayed work to schedule periodic sampling.

Example behaviour:

```text
wait for sampling interval
read sensors
store record
update BLE advertisement
return to idle
```

This avoids continuous busy-waiting and supports a more power-aware design.

## Message Queues

BLE callbacks should not perform heavy processing directly. Events and received records can be passed to the main application using `k_msgq`.

Example uses:

- received sensor records,
- BLE connection events,
- upload events,
- dashboard output records.

## Mutexes and Semaphores

The local record buffer may be accessed by both the sampling logic and BLE transfer logic. Mutexes or semaphores can be used to avoid data corruption.

## Sensor API

The fixed sensor nodes will use Zephyr’s sensor API where available to read environmental values such as temperature, humidity, pressure, and available gas/air-quality readings.

## USB Serial / UART

The base node will forward uploaded records to the PC using USB serial or UART. The PC dashboard will parse the received data.

## Power-Aware Design

Power saving is considered through:

- periodic sampling,
- batch record transfer,
- configurable BLE advertising interval,
- local buffering,
- avoiding continuous streaming,
- optional battery status reporting.