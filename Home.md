Welcome to the AV-Firehorn-Rpi wiki!

***

## State machine
![FSM_Firehorn_FlightComputer_Alexis](https://github.com/EPFLRocketTeam/AV-Firehorn-Rpi/assets/105435745/1d4cc45c-db8d-4019-a6fd-cbb3c57b98e9)
## State description
### Idle on ground
| FROM            | CONDITION   | COMMAND    |
|-----------------|-------------|------------|
| Error on ground | No errors   | Go to idle |
| Armed           | No pressure | Go to idle |

Rocket on the pad, low sensor sampling rate.
### Calibration
| FROM           | CONDITION | COMMAND           |
|----------------|-----------|-------------------|
| Idle on ground | -         | Go to calibration | 

Calibration mode to calibrate sensors (accelerometer, gyroscope, barometer, Kalman filter, etc.)
### Error on ground


***
