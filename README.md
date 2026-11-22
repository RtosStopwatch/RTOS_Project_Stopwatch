# RTOS Stopwatch/Timer System

Project for the course Real Time Systems (EFS8050-3005)
Team: Paula, Jan, Jihu

## 1. Overview

We built a stopwatch on an ESP32-S3 with an SSD1306 OLED display and FreeRTOS. The stopwatch is controlled over the Serial Monitor. The display shows the status (READY, RUNNING, PAUSED) and the elapsed time as MM:SS.t (minutes, seconds, tenths of a second).

The project is split into three FreeRTOS tasks:

- **serialTask** reads characters from the Serial Monitor and checks them.
- **timeTask** changes the stopwatch state when a command arrives.
- **oledTask** calculates the elapsed time and draws it on the display every 100 ms.

The tasks talk to each other through a queue (commands) and a mutex (shared stopwatch data and display)

## 2. Usage

Open the Serial Monitor at 115200 baud and send s or r. The line ending setting does not matter. Wiring, libraries and upload steps are in section 6.

| Command | What happens |
| --- | --- |
| s when READY | Start from zero |
| s when RUNNING | Pause, keep the time |
| s when PAUSED | Resume from the saved time |
| r | Stop and reset to zero (READY) |
| anything else | Help message in the Serial Monitor, stopwatch unchanged |

## 3. Architecture

```mermaid
flowchart LR
    PC["Serial Monitor"] --> S["serialTask (prio 2)"]
    S -->|"s / r"| Q["commandQueue (5 chars)"]
    Q --> T["timeTask (prio 2)"]
    T -->|"changes state"| R["stopwatch state + display buffer"]
    O["oledTask (prio 1)"] -->|"reads state, draws time"| R
    O -->|"display.display() over I2C"| D["OLED"]
    M["oledMutex"] -.-> R
```

| Task | Priority | Waits on |
| --- | --- | --- |
| serialTask | 2 | vTaskDelay 20 ms |
| timeTask | 2 | xQueueReceive (blocks until a command arrives) |
| oledTask | 1 | vTaskDelayUntil 100 ms |

All tasks are pinned to the same core (app_cpu). serialTask and timeTask have a higher priority than oledTask, so ready input and control tasks take precedence over a periodic redraw. If oledTask already holds oledMutex, timeTask waits for it to finish the transfer. The stack sizes are our own choice and we did not measure the real stack usage.

Shared data protected by oledMutex: running, startedAt, savedTicks and the display object.

## 4. The three tasks

### 4.1 serialTask

serialTask is the input part. In an endless loop it reads every available character with Serial.read(). If the character is s or r, it is sent to commandQueue with xQueueSend(). Newline and carriage return are ignored. Any other character prints a help message. After that the task sleeps for 20 ms with vTaskDelay() so other tasks can run.

Design choices:

- The task only reads and checks input. It never touches the stopwatch or the display, so it does not need the mutex.
- The queue copies the character, so the local variable command can be reused right away.
- portMAX_DELAY means that serialTask waits if the queue is full, so no command gets lost.
- The 20 ms delay avoids busy polling the serial port.


### 4.2 timeTask

timeTask is the logic of our stopwatch and controls it. It waits for xQueueReceive() and only runs when a command, that means s or r is in the queue. It reads the current tick count at that point, takes oledMutex, changes the state and releases the mutex after that again.

The stopwatch uses three variables:

| Variable | Meaning |
| --- | --- |
| running | true while the stopwatch is counting |
| startedAt | tick count of the last start or resume |
| savedTicks | time collected in earlier running phases |

elapsedTicks(now) is returning the savedTicks + (now - startedAt) while running, otherwise just the savedTicks.

- Start/resume: startedAt = now; running = true; status RUNNING.
- Pause: savedTicks = elapsedTicks(now) first; then running = false. In this case the order matters because if we don't do it that way the last running part would be lost.
- Reset: running = false; savedTicks = 0; status READY.

We do not count up the variables every 100 ms. We only compare the tick counts. That is the reason that the paused time is never counted and also that a late display update can't make us lose some time. Example: If the stopwatch is running for 5 s, then we send another s to pause it. After 9 s pause we send another s to resume it. Then we let it run for 8 s. At the end the oled shows us 13 s.

### 4.3 oledTask

The OLED shows two things that change at different rates. A command changes the status on the top row, while the elapsed time below it needs a regular refresh. On each refresh, `oledTask` takes `oledMutex`, reads the elapsed ticks and converts them to tenths of a second using the configured FreeRTOS tick rate:

```cpp
unsigned long tenths = (uint64_t)elapsedTicks(xTaskGetTickCount()) * 10 / configTICK_RATE_HZ;
```

Casting to 64 bits keeps the multiplication from overflowing before the division. The task clears just the time area, formats the result as minutes, seconds and tenths, and calls `display.display()` to send the entire buffer over I2C. This also makes the latest status written by `timeTask` visible. For example, after a reset the next refresh shows both READY and 00:00.0.

Both tasks use the same mutex because they share the stopwatch variables, the display buffer and drawing settings such as the cursor position. Holding it through the transfer keeps the status and time consistent within a frame. If the higher-priority `timeTask` waits on the mutex, priority inheritance temporarily raises the priority of the task holding it.

After releasing the mutex, `oledTask` calls `vTaskDelayUntil(&lastWake, pdMS_TO_TICKS(100))`. Each wake time is based on the previous scheduled wake time, so drawing time does not accumulate as drift in the refresh schedule.

## 5. Testing

We tested the stopwatch on our ESP32-S3.

| Test | Steps | Expected | Result |
| --- | --- | --- | --- |
| Startup | Reset the board. | The OLED shows READY and 00:00.0. | Pass // the OLED showed READY and 00:00.0. |
| Start | Send s. | The stopwatch starts counting. | Pass // the OLED showed RUNNING and the time increased. |
| Pause | Send s while running. | The OLED shows PAUSED and the time stays the same. | Pass // the display still showed the same time after multiple sekonds. |
| Resume | Send s while paused. | The stopwatch continues from the saved time. | Pass // counting continued from the value shown during the pause. |
| Reset while running | Send r while running. | The stopwatch returns to READY at 00:00.0. | Pass // the time returned to zero and stayed there. |
| Reset while paused | Pause the stopwatch, then send r. | The stopwatch returns to READY at 00:00.0. | Pass // the OLED showed READY and 00:00.0. |
| Invalid input | Send x, then uppercase S. | The Serial Monitor shows a help message for each input. The stopwatch stays in its current state. | Pass // both inputs produced a help message and the state stayed the same. |
| Minute change | Let the stopwatch run past 1 minute. | The display changes from 00:59.9 to 01:00.0. | Pass // the display showed 01:00.0 at the minute mark. |
| Accuracy | Run the ESP32 stopwatch alongside a phone stopwatch for about 60 s. | Both show approximately the same elapsed time. | Pass // both stopwatches showed approximately the same time after 60 s. |

## 6. Hardware, software and build

The stopwatch uses an ESP32-S3 board, a 128 × 64 SSD1306 I2C OLED at address `0x3C`, and a computer with a USB data cable. The Serial Monitor provides the controls.

| OLED pin | ESP32-S3 connection |
| --- | --- |
| SDA | GPIO 8 |
| SCL | GPIO 9 |
| GND | GND |
| VCC | Use the supply voltage specified for your OLED module. Its I2C signals must be compatible with 3.3 V GPIO. |

1. With the board disconnected from USB, wire the OLED as shown above. Then connect the board to the computer.
2. In Arduino IDE, install **esp32 by Espressif Systems** using Boards Manager. This package includes FreeRTOS.
3. In Library Manager, install **Adafruit SSD1306** and **Adafruit GFX Library**, including their dependencies.
4. Open [RTOS_Stopwatch.ino](RTOS_Stopwatch/RTOS_Stopwatch.ino), select the board profile matching your ESP32-S3 and its USB port, then upload the sketch.
5. Open the Serial Monitor at **115200 baud**. Verify that the OLED shows READY and 00:00.0. For a short demo, send `s` to start, `s` to pause, and `s` to resume. Send `r` while it is running and check that the time returns to zero and stays there.

## 7. Limitations and possible improvements

- The 100 ms refresh period is a target. A status change appears on the next frame, and the tests in section 5 did not measure worst-case input-to-display latency.
- The mutex is held during the I2C transfer. If this wait becomes significant, one possible improvement is to give a single task ownership of the display and send it state updates.
- Elapsed time is stored in `TickType_t`. Once the accumulated running time exceeds that type’s range, the displayed elapsed time wraps around.
- Startup errors are reported in the Serial Monitor. After correcting a wiring or address issue, reset the board to retry initialization.
- Physical buttons could be added by sending their commands to the existing queue.

## 8. Team contributions

| Member | Implementation | Report |
| --- | --- | --- |
| Paula | Serial input and command queue producer (`serialTask`) | Overview, usage, architecture diagram and section 4.1 |
| Jan | Stopwatch state transitions and elapsed-time logic (`timeTask`) | Section 4.2 and testing |
| Jihu | OLED refresh (`oledTask`) and display wiring | Section 4.3, hardware and build, limitations and references |

## 9. References

- [FreeRTOS documentation](https://www.freertos.org/Documentation/00-Overview)
- [Espressif FreeRTOS API for ESP32-S3](https://docs.espressif.com/projects/esp-idf/en/stable/esp32s3/api-reference/system/freertos_idf.html)
- [Arduino-ESP32 documentation](https://docs.espressif.com/projects/arduino-esp32/en/latest/)
- [Adafruit SSD1306 display library](https://github.com/adafruit/Adafruit_SSD1306)
- [Adafruit GFX graphics library](https://github.com/adafruit/Adafruit-GFX-Library)
