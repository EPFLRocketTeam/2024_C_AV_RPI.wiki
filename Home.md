Welcome to the AV-Firehorn-Rpi wiki!

***

## State machine
![FSM_Firehorn_FlightComputer_Alexis](https://github.com/EPFLRocketTeam/AV-Firehorn-Rpi/assets/105435745/36d70f8b-57ed-4acd-b1d7-8dd41434fcb9)

## State description

### Idle on ground
| FROM                  | CONDITION                        | COMMAND                  |
|-----------------------|----------------------------------|--------------------------|
| Error on ground | No errors | Go to Idle on ground |
| Armed | No pressure | Go to Idle on ground |

Rocket on the pad, low sensor data storing rate.

### Calibration
| FROM                  | CONDITION                        | COMMAND                  |
|-----------------------|----------------------------------|--------------------------|
| Idle on ground | - | Go to Calibration | 

Calibration mode to calibrate sensors (accelerometer, gyroscope, barometer, Kalman filter, etc.)

### Error on ground
| FROM                  | CONDITION                        | COMMAND                  |
|-----------------------|----------------------------------|--------------------------|
| IDLE (on ground) | Sensor errors or software errors | - |

Safe error state to fix electronics and software.

### Armed
| FROM                  | CONDITION                        | COMMAND                  |
|-----------------------|----------------------------------|--------------------------|
| Idle on ground | -         | Go to Armed |
| Error Armed    | No errors | Go to Armed |
| Manual Vent    | -         | Go to Armed |
| Pressurization | -         | Go to Armed |

Like Idle on ground, but unsafe state, for safety.

### Manual Vent
| FROM                  | CONDITION                        | COMMAND                  |
|-----------------------|----------------------------------|--------------------------|
| Armed | - | Go to Manual vent |

Manual venting from the pad.

### Pressurization
| FROM                  | CONDITION                        | COMMAND                  |
|-----------------------|----------------------------------|--------------------------|
| Armed | - | Go to Pressurization |

Manual pressurization from the pad.

### Thrust sequence
| FROM                  | CONDITION                        | COMMAND                  |
|-----------------------|----------------------------------|--------------------------|
| Armed | Pressure above certain level | Go to Thrust sequence |

Initiating thrust sequence. Send thrust sequence start to propulsion board. Start sensor sampling and data storing at a high rate.

### Idle on flight
| FROM                  | CONDITION                        | COMMAND                  |
|-----------------------|----------------------------------|--------------------------|
| Thrust sequence | End of thrust sequence | - |
| Recovery first stage | Recovery first stage finished | - |
| Recovery second stage | Recovery second stage finished | - |

End of thrust sequence received by propulsion board. Rocket gliding, keep high sensor sampling and data storing rate. Vent everything.

### Recovery first event
| FROM                  | CONDITION                        | COMMAND                  |
|-----------------------|----------------------------------|--------------------------|
| Idle on flight | Apogee reached | - |

Deploying drogue parachute. Deployment 3s +/-2 s after apogee.

### Recovery second event
| FROM                  | CONDITION                        | COMMAND                  |
|-----------------------|----------------------------------|--------------------------|
| Idle on flight | Apogee reached | - |

Deploying main parachute. Deployment between 450m and 150m above ground level.

### Landed safe
| FROM                  | CONDITION                        | COMMAND                  |
|-----------------------|----------------------------------|--------------------------|
| Idle on flight | Landed | - |

Safe landed state, can recover the rocket. Landed state determined with sensor (e.g. barometric pressure unchanging at 1 bar).

### Emergency recovery
| FROM                  | CONDITION                        | COMMAND                  |
|-----------------------|----------------------------------|--------------------------|
| Thrust sequence | - | Go to Emergency recovery |
| Idle on flight | - | Go to Emergency recovery |

Manually controlled emergency recovery state. Need to deploy the two stages and vent everything.

### Landed unsafe
| FROM                  | CONDITION                        | COMMAND                  |
|-----------------------|----------------------------------|--------------------------|
| Emergency recovery | Landed | - |

Unsafe landed state after emergency recovery. Landed state determined with sensor (e.g. barometric pressure unchanging at 1 bar).

***
