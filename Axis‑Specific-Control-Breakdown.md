This diagram isolates each axis and shows exactly what influences it.
It’s extremely helpful for tuning and debugging.

```ASCII
+---------------------------------------------------------------+
|                           X / Y Axes                          |
+---------------------------------------------------------------+
|                                                               |
|   Position Error  --->  PID_X / PID_Y  --->  Velocity Damping |
|                                                               |
|   Inputs:                                                     |
|     - est.position.x / y                                      |
|     - est.velocity.x / y                                      |
|     - setpoint.x / y                                          |
|                                                               |
|   Outputs:                                                    |
|     - lr_cmd (X)                                              |
|     - fb_cmd (Y)                                              |
+---------------------------------------------------------------+


+---------------------------------------------------------------+
|                           Z Axis                              |
+---------------------------------------------------------------+
|                                                               |
|   Altitude Error  --->  PID_Z                                 |
|                                                               |
|   Inputs:                                                     |
|     - est.position.z                                          |
|     - setpoint.z                                              |
|                                                               |
|   Outputs:                                                    |
|     - ud_cmd                                                  |
+---------------------------------------------------------------+


+---------------------------------------------------------------+
|                           Yaw Axis                            |
+---------------------------------------------------------------+
|                                                               |
|   Yaw Error  --->  PID_YAW  --->  Yaw-Rate Damping            |
|                                                               |
|   Inputs:                                                     |
|     - est.attitude.yaw                                        |
|     - est.angular_velocity.z (yaw-rate)                       |
|     - target_yaw                                              |
|                                                               |
|   Outputs:                                                    |
|     - yaw_cmd                                                 |
+---------------------------------------------------------------+
```