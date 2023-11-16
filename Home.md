Welcome to the AV-Firehorn-Rpi wiki!

***

## State machine
![FSM_Firehorn_FlightComputer_Alexis](https://github.com/EPFLRocketTeam/AV-Firehorn-Rpi/assets/105435745/15f54516-1cac-42ae-9e42-f6f346aac8ad)

## State description
### Idle on ground
| FROM            | CONDITION   | COMMAND              |
|-----------------|-------------|----------------------|
| Error on ground | No errors   | Go to Idle on ground |
| Armed           | No pressure | Go to Idle on ground |

Rocket on the pad, low sensor sampling rate.
### Calibration
| FROM           | CONDITION | COMMAND           |
|----------------|-----------|-------------------|
| Idle on ground | -         | Go to Calibration | 

Calibration mode to calibrate sensors (accelerometer, gyroscope, barometer, Kalman filter, etc.)
### Error on ground
| FROM             | CONDITION                  | COMMAND |
|------------------|----------------------------|---------|
| IDLE (on ground) | Sensors or software errors | -       |

Safe error state to fix electronics and software.
### Armed
| FROM           | CONDITION | COMMAND     |
|----------------|-----------|-------------|
| Idle on ground | -         | Go to Armed |
| Error Armed    | No errors | Go to Armed |
| Manual Vent    | -         | Go to Armed |
| Pressurization | -         | Go to Armed |

Like Idle on ground, but unsafe state, for safety.
### Manual Vent
| FROM  | CONDITION | COMMAND           |
|-------|-----------|-------------------|
| Armed | -         | Go to Manual vent |

Manual venting from the pad.

### Pressurization
| FROM  | CONDITION | COMMAND              |
|-------|-----------|----------------------|
| Armed | -         | Go to Pressurization |

Manual pressurization from the pad.

### Thrust sequence

***
