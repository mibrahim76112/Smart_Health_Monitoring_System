# Smart Health Monitoring System (ESP32)

A semester project for our Embedded System Design course. The idea was to build a
small monitoring device around an ESP32 that reads a few sensors and pushes the
values to a phone through the Blynk app, so you can keep an eye on things remotely.

It runs the sensor readings as separate FreeRTOS tasks instead of doing everything
in `loop()`, mostly because we wanted each sensor to update on its own timing and
not block the others.

## How it works

![System flowchart](Flowchart.jpeg)

The flow is straightforward:

1. **Sensors** – four sensors (heartbeat, gas/smoke, ultrasonic and GPS) feed their
   readings into the ESP32.
2. **ESP-32 (priority handler)** – each sensor runs as its own FreeRTOS task with its
   own priority, so readings update independently without blocking each other.
3. **Output** – the processed values are pushed out two ways: shown on the sensor data
   display and sent up to the cloud server / Blynk mobile app for remote monitoring.
4. **Threshold check** – every reading is compared against its threshold. If a value
   goes over the limit, the on-board **emergency warning** (LED / buzzer) is triggered.

## What it does

- **Heartbeat sensor** – reads a pulse sensor on an analog pin and sends the value to Blynk.
- **MQ gas sensor** – detects gas/smoke and lights an on-board LED when it goes over the threshold.
- **Ultrasonic (HC-SR04)** – measures distance and triggers a buzzer when something gets too close (under 5 cm).
- **NEO-6M GPS** – reads latitude, longitude, speed, altitude and date over the second serial port.

All the live values show up in the Blynk dashboard on these virtual pins:

| Virtual pin | Value        |
|-------------|--------------|
| V0          | Gas sensor   |
| V1          | Distance (cm)|
| V2          | Heartbeat    |
| V3          | Altitude (m) |
| V4          | Latitude     |

## Hardware

- ESP32 dev board
- Pulse/heartbeat sensor
- MQ series gas sensor
- HC-SR04 ultrasonic sensor
- NEO-6M GPS module
- Buzzer + a couple of LEDs

### Pin connections

| Component          | ESP32 pin        |
|--------------------|------------------|
| Ultrasonic TRIG    | 26               |
| Ultrasonic ECHO    | 25               |
| Buzzer             | 18               |
| Heartbeat (analog) | 33               |
| Heartbeat LED      | 32               |
| Gas sensor input   | 4                |
| Gas sensor LED     | 2                |
| GPS RX / TX        | 16 / 17 (Serial2)|

## Getting it running

1. Install the Arduino IDE and add the ESP32 board support.
2. Install these libraries from the Library Manager:
   - Blynk
   - TinyGPSPlus
3. Copy `secrets.h.example` to `secrets.h` and put in your own values:
   - your Blynk template ID, template name and auth token
   - your WiFi name and password
4. Open `Smart_Health_Monitoring_System.ino`, select your ESP32 board and port, and upload.

`secrets.h` is in `.gitignore` so your credentials stay off GitHub. Don't commit it.

## Note on credentials

The very first version of this had the Blynk token and WiFi password written straight
into the sketch. That's fine on a bench but obviously not something you want in a public
repo, so they've been moved into `secrets.h`. If you're reusing an old token that was
public at some point, regenerate a new one in Blynk to be safe.

## Report

`SmartHealthMonitoring_ProjectReport.pdf` has the full write-up with the block diagram,
wiring and results if you want more detail.
