Welcome to the AV-Firehorn-Rpi wiki!

***

## Finite State Machine  
![Finite_State_Machine_Diagram](https://github.com/EPFLRocketTeam/AV-Firehorn-Rpi/assets/108492364/dbf651eb-3591-4f10-b75d-87330d4176d4)


## States description

### IDLE  
 - Initial state, the rocket is at rest.  
 - Rocket on the pad, low sensor data storing rate. 
 
| From                 | Condition                       | Command                  |
|----------------------|---------------------------------|--------------------------|
| ERROR ON GROUND, CALIBRATION | - | RECOVER | 

### CALIBRATION
 - Calibration mode to calibrate the sensors (accelerometer, gyroscope, barometer, Kalman filter) and warm-up the GPS.  

| From                  | Condition                      | Command                 |
|-----------------------|--------------------------------|-------------------------|
| IDLE | - | CALIBRATE | 

### ERROR ON GROUND  
 - Safe error state that rises upon electronics or mechanical problems.   

| From                  | Condition                        | Command                  |
|-----------------------|----------------------------------|--------------------------|
| CALIBRATION | Sensor not detected, Radio signal lost | - |
| MANUAL | The operation does not product the desired effect | - |
| ARMED | Problem with the pressurizer valve or with a venting valve | - |

### READY STEADY
| From                  | Condition                        | Command                  |
|-----------------------|----------------------------------|--------------------------|
| CALIBRATION | All the sensors are properly calibrated and ready for use | - |
| MANUAL | - | GET READY

### MANUAL  
 - From this state, we can manually actuate any critical device such as the valves to check that they operate properly.  

| From                  | Condition                        | Command                  |
|-----------------------|----------------------------------|--------------------------|
| READY STEADY | - | MANUAL OPERATION |

### ARMED  
 - The rocket is ready for pressurization.

| From                  | Condition                        | Command                  |
|-----------------------|----------------------------------|--------------------------|
| READY STEADY | - | ARM |

### THRUST SEQUENCE  
 - Initiating thrust sequence. From here, can send an IGNITE command to the propulsion board. Start sensor sampling and data storing at a high rate.  

| From                  | Condition                        | Command                  |
|-----------------------|----------------------------------|--------------------------|
| ARMED | Pressure above certain level | IGNITION |

### ASCENT  
 - Keep a high sensor sampling and data storing rate.

| From                  | Condition                        | Command                  |
|-----------------------|----------------------------------|--------------------------|
| THRUST SEQUENCE | The engine properly ignited and a liftoff has been detected | - |

### DESCENT  
 - The rocket reached the apogee. Vent to depressurize the tanks.  
 - The recovery commands can be sent to the recovery board in this state only.  

| From                  | Condition                        | Command                  |
|-----------------------|----------------------------------|--------------------------|
| ASCENT | Apogee detected | - |

### LANDED  
| From                  | Condition                        | Command                  |
|-----------------------|----------------------------------|--------------------------|
| ASCENT | The vehicle is immobile and fully depressurized | - |

### ERROR ON FLIGHT  
 - Manually triggered to try to prevent damage to the vehicle. 
 - Immediately gives the command to the propulsion board to shutdown the engine and depressurize the tanks. 

| From                  | Condition                        | Command                  |
|-----------------------|----------------------------------|--------------------------|
| THRUST SEQUENCE, ASCENT | - | ABORT |
| DESCENT | - | MANUAL DEPLOY |

## Commands sent by GS  

| Name        | Description      |
|-------------|------------------|
| CALIBRATE | Move to CALIBRATION and start calibrating the sensors |
| RECOVER | Move back to IDLE |
| MANUAL OPERATION | Move to MANUAL to perform operation tests on servos |
| ARM | Move to ARMED and arm the system |
| IGNITION | Move to THRUST SEQUENCE and ignite the engine |
| ABORT | Move to ERROR ON FLIGHT and lock transitions |
| MANUAL DEPLOY | Move to ERROR ON FLIGHT and manually deploy the recovery system |
|-------------|------------------|
| SERVO LOX | Open/close the LOx injection valve |
| SERVO FUEL | Open/close the Ethanol injection valve |
| VENT LOX | Open/close the LOx venting valve |
| VENT FUEL | Open/close the Ethanol venting valve |
| PRESSURIZE | Open/close the pressurant valve |


***
