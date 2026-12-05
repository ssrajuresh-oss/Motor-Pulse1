# Motor Pulse — Motor Condition Monitoring Prototype

Motor Pulse is an embedded motor-condition monitoring prototype. It observes vibration and temperature, compares measurements with a baseline recorded during normal operation, and provides local LED/buzzer warnings.

> **Prototype only:** validate on a safe test rig. This is not certified industrial protection or a proven predictive-maintenance product.

## Problem
Unexpected vibration and overheating can indicate developing motor problems. This project demonstrates a low-cost way to monitor these indicators in a student laboratory or workshop.

## Implemented firmware features
- ESP32 reads three-axis acceleration from an MPU6050 over I²C.
- Vibration RMS is calculated over 256 samples.
- A 256-point radix-2 FFT with Hann window estimates dominant vibration frequency.
- Eight normal-operation windows are used for baseline calibration and threshold calculation.
- DS18B20 temperature reading uses median filtering; default warning threshold is 50 °C with 2 °C hysteresis.
- Least-squares linear regression over the latest 12 RMS windows forecasts a trend five windows ahead. This is a simple statistical estimate, **not a trained ML model**.
- Confirmation/clear windows, sensor fault detection, red/green LEDs and buzzer.
- Serial Monitor at 115200 baud: send `c` to recalibrate and `s` to print spectrum.

## Hardware and pin mapping
| Component / signal | ESP32 GPIO / notes |
|---|---|
| MPU6050 SDA | GPIO 21 |
| MPU6050 SCL | GPIO 22 |
| DS18B20 data | GPIO 4; 4.7 kΩ pull-up to 3.3 V |
| Red LED | GPIO 25, with series resistor |
| Green LED | GPIO 26, with series resistor |
| Active buzzer | GPIO 27 |
| Common ground | Connect all grounds |

Parts: ESP32 development board, MPU6050 module, DS18B20, 4.7 kΩ resistor, LEDs with series resistors, active buzzer, breadboard, jumpers and suitable power supply. Check module voltage requirements and ESP32 GPIO limits before wiring. Securely mount the accelerometer to the motor housing.

## Setup
1. Install Arduino IDE and ESP32 board support.
2. Install **OneWire** and **DallasTemperature** libraries using Library Manager.
3. Open `firmware/MotorGuard.ino` (canonical copy of the imported `Machine-Pulse` source).
4. Select the matching ESP32 board and port; verify wiring and upload.
5. Open Serial Monitor at 115200 baud. Run the motor in a stable, normal condition during calibration.
6. Send `c` to recalibrate after changing the sensor mount or normal operating condition; send `s` to print the spectrum.

## Workflow
Sensor acquisition → RMS vibration calculation and FFT → normal baseline comparison → trend estimate → temperature threshold check → local status → LED/buzzer.

## Testing
See [docs/TESTING.md](docs/TESTING.md). Record real test results; do not claim tests passed until performed.

## Limitations and honest scope
- Firmware currently outputs locally through Serial. Wi-Fi, MQTT, cloud dashboard, remote notifications and persistent data logging are not implemented.
- Trend forecasting is linear regression, not a trained machine-learning model.
- The code does not diagnose a specific bearing, rotor or alignment fault.
- The configured threshold is a prototype value, not a universal motor temperature limit.
- The nominal sample interval must be measured on the assembled hardware; I²C and execution overhead can affect actual sampling timing.
- Do not use this prototype as the sole safety or protection system for machinery.

## Repository
- `firmware/MotorGuard.ino` — canonical sketch
- `Machine-Pulse` — original imported source retained for traceability
- `docs/TESTING.md` — verification checklist
- `docs/index.html` — GitHub Pages project overview

## Contributors
Project owner: [Rajuresh S](https://linkedin.com/in/rajuresh-s-a841b0396). Acknowledge the original author and all teammates in the event submission.

## License
No license has been declared. Agree on licensing with all contributors before adding one.
