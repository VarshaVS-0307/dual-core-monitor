# ESP32 Dual-Core FreeRTOS Sensor & LED Controller

Demonstrates multitasking on the ESP32's two cores using FreeRTOS. One task samples an analog sensor, the other reads the shared value and drives an LED based on a threshold. A **mutex** protects the shared variable.

## Features

- Two FreeRTOS tasks pinned to separate cores with `xTaskCreatePinnedToCore`
- Thread-safe data sharing using a mutex (`SemaphoreHandle_t`)
- 12-bit ADC reading (0–4095)
- Threshold-based LED control
- Serial debug output showing which core each task runs on

## Architecture

```mermaid
flowchart LR
    S[Analog sensor<br/>GPIO34] --> T1
    subgraph Core 0
        T1[Sensor Task<br/>every 100 ms]
    end
    T1 -- "mutex-protected<br/>sensorValue" --> T2
    subgraph Core 1
        T2[Control Task<br/>every 500 ms]
    end
    T2 --> L[LED<br/>GPIO2]
```

| Task | Core | Period | Responsibility |
|------|------|--------|----------------|
| `readSensor` | 0 | 100 ms | Read ADC, write to shared `sensorValue` under mutex |
| `controlActuator` | 1 | 500 ms | Copy `sensorValue` under mutex, compare with `threshold`, switch LED |

## Hardware

- ESP32 development board
- Analog sensor, or a potentiometer, on **GPIO34** (input-only ADC pin)
- LED on **GPIO2** (the on-board LED on many boards, or an external LED with a series resistor)

| Signal | Pin |
|--------|-----|
| Sensor input | GPIO34 |
| LED output | GPIO2 |

## Configuration

| Parameter | Default | Description |
|-----------|---------|-------------|
| `threshold` | `2000` | ADC count above which the LED turns ON (about 1.6 V nominal; the ESP32 ADC is non-linear) |
| Sensor task delay | `100 ms` | Sampling interval |
| Control task delay | `500 ms` | Control and print interval |
| Task stack size | `2048` bytes | Increase if you see stack overflow resets |

## Build & Upload

Arduino IDE

1. Install the ESP32 board package (*Boards Manager → "esp32" by Espressif*).
2. Select your board (e.g. *ESP32 Dev Module*).
3. Open the sketch, then click **Upload**.
4. Open the Serial Monitor at **115200 baud**.

PlatformIO (`platformio.ini`)

```ini
[env:esp32dev]
platform = espressif32
board = esp32dev
framework = arduino
monitor_speed = 115200
```

## Sample Output

```
Core 0 → Sensor Task Running
Core 1 → Control Task Running
Sensor Value: 2431
LED ON
----------------------
```
