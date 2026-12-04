# network-connected-night-light
ESP32 night light that publishes LDR readings over MQTT with non-blocking reconnect and offline buffering.
# Network-Connected Night Light (ESP32 + MQTT)

An ESP32 night light that publishes light-sensor readings over WiFi using MQTT, reconnects automatically when the network drops, and buffers readings while offline.

Builds on my previous project: [non-blocking-night-light](https://github.com/rohitgirase09/non-blocking-night-light)

## What it does

- Reads an LDR (light sensor) every 2 seconds and switches an LED on when it is dark.
- Publishes every reading to an MQTT broker as JSON, for example `{"t":12345,"v":2310}`.
- If WiFi or the broker goes down, it keeps sampling and stores readings in memory.
- When the connection returns, it sends the stored readings automatically.
- No `delay()` is used anywhere, so the loop never blocks.

## How to run it

**Simulator:** https://wokwi.com/projects/482484715491978241

1. Open the Wokwi project.
2. Add the `PubSubClient` library in the Library Manager.
3. Press Play and open the Serial Monitor.

**Pins**
- LDR sensor: GPIO 34
- LED (through a 220 ohm resistor): GPIO 26

**Settings**
- WiFi: `Wokwi-GUEST` (no password)
- Broker: `broker.hivemq.com`, port 1883
- Topic: `rohitgirase09/nightlight/reading`

**To see the data arriving**
1. Open https://www.hivemq.com/demos/websocket-client/
2. Click Connect.
3. Click Add New Topic Subscription, enter `rohitgirase09/nightlight/reading`, QoS 0, and click Subscribe.
4. Messages appear every 2 seconds while the simulation is running.

## Wiring diagram

<img width="1018" height="672" alt="Screenshot 2026-12-04 192605" src="https://github.com/user-attachments/assets/f8de9372-e9a1-4061-90de-c213a9a44aa5" />


## How each requirement is met

| Requirement | How it is done |
|---|---|
| Data published over WiFi or MQTT | `client.publish()` sends each reading to the HiveMQ public broker |
| Reconnect logic that works | `maintainConnection()` checks WiFi and MQTT every loop and retries every 5 seconds without blocking |
| Readings buffered while offline | Every reading goes into a ring buffer of 50 entries; `flushBuffer()` sends them when the connection is back |

## Evidence of data arriving

**MQTT messages received in the HiveMQ web client**

<img width="1332" height="772" alt="Screenshot 2026-12-04 191457" src="https://github.com/user-attachments/assets/b471ad66-3e04-48a2-b0b5-8a807cdd297f" />


**Serial Monitor while offline (readings being buffered)**

<img width="478" height="618" alt="Screenshot 2026-12-04 194016" src="https://github.com/user-attachments/assets/cbd5860a-39e3-4719-85f2-02093a59caf0" />


**Serial Monitor after reconnecting (buffered readings being sent)**

<img width="561" height="476" alt="Screenshot 2026-12-04 194134" src="https://github.com/user-attachments/assets/b86c4b76-dbbf-408c-8edd-df4cd80e28e0" />


## Design decisions

- **MQTT:** lightweight and well suited to small devices.
- **Public HiveMQ broker:** needs no account, so it is simple to run and test.
- **Ring buffer of 50 readings:** memory use is fixed, so it cannot run out. When full, the oldest reading is dropped.
- **Same path for online and offline:** every reading is added to the buffer first and sent from there. This keeps the logic simple.
- **Non-blocking retry every 5 seconds:** no `while` loop waiting for WiFi, no `delay()`, so sensing and the LED keep working during an outage.
- **QoS 0:** readings are frequent and non-critical, and the buffer protects against loss during outages.
- **Small flush batches (5 per loop):** the loop stays responsive while catching up after an outage.

## Limitations

- Timestamps are milliseconds since boot, because the board has no real-time clock.
- The buffer lives in RAM, so it is lost if the board resets.
- The broker is public, so anyone could read the topic. No private data should be sent.
- [DELETE THIS LINE IF YOU DID NOT USE IT: The network outage was simulated with a test flag in the code, because the simulator cannot easily drop WiFi.]
