# Integration 1.0
## Specifications

### Features
---
- [x] UI General Frame
- [x] ADS1115 Temperature Mapping
- [x] Ultrasonic Sensor Measuring
- [x] IR Sensor Presence Detecting
- [x] Keylogging Events for UI
- [x] Keyboard Motor Control (ON/OFF) 
- [x] Camera Operation
- [x] Sever Deployment for Camera Streaming
- [x] Pump Activation

---

### Dependencies
---
---

### Required GPIOs
---
| Feature           | GPIO |
| :---------------- | :---:|
| Left Motor PWM    | 12 |
| Left Motor FWD    | 17 |
| Left Motor BWD    | 27 |
| Right Motor PWM   | 13 |
| Right Motor FWD   | 23 |
| Right Motor BWD   | 22 |
| ADS1115 Data R.   | **17** |
| ADS1115 I2C In    | 2 |
| ADS1115 I2C Out   | 3 |
| L393M Flame 1     | **22** |
| L393M Flame 2     | **26** |
| Pump              | **27** |
| Ultrasonic Echo   | 24 |
| Ultrasonic Trig   | **23** |
| IR Presence       | **12** |
---
 