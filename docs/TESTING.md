# Verification Plan

Perform these checks on a safe, guarded, low-voltage test rig. Record actual observations; do not mark a test passed until it has been performed.

| ID | Test | Procedure | Expected observation | Result |
|---|---|---|---|---|
| T01 | MPU6050 detection | Start with sensor connected | Serial reports MPU6050 connected | Not recorded |
| T02 | MPU6050 fault | Disconnect sensor while powered down, then restart | Sensor error is reported and warning outputs activate | Not recorded |
| T03 | DS18B20 detection | Start with temperature sensor connected | Sensor count is non-zero and temperature appears | Not recorded |
| T04 | Temperature fault | Disconnect data line while powered down, then restart | Temperature fault is reported | Not recorded |
| T05 | Baseline | Run motor in stable normal condition through startup calibration | Eight windows complete and limits are printed | Not recorded |
| T06 | Recalibration | Send `c` in Serial Monitor | Calibration starts again | Not recorded |
| T07 | Spectrum output | Send `s` | Frequency/amplitude rows are printed once | Not recorded |
| T08 | Vibration response | Apply only a controlled, safe vibration change | RMS/FFT warning may occur after confirmation windows | Not recorded |
| T09 | Temperature response | Use a controlled temperature test within sensor ratings | Threshold and hysteresis behavior can be observed | Not recorded |
| T10 | Return to normal | Restore normal test condition | Warning clears after configured clear windows | Not recorded |

## Safety and measurement notes
- Never touch moving shafts, belts, couplings or exposed rotating parts.
- Do not intentionally create unsafe imbalance or overheat the motor.
- Use a low-voltage training motor, guard moving parts and secure the accelerometer.
- Keep wiring away from rotating components.
- Verify the actual sample interval with instrumentation before claiming frequency accuracy; I²C and code execution add timing overhead.
- The 50 °C temperature threshold is a prototype default, not a universal motor limit.

For each test run record: motor type/rating, supply, load, sensor mounting position, ambient temperature, baseline RMS, vibration limit, dominant frequency, measured temperature, warning state and date.
