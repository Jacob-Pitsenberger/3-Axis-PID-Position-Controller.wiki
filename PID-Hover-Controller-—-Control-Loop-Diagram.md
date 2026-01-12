# PID Hover Controller — Control Loop Diagram

```ASCII
                          +-----------------------------+
                          |         Environment         |
                          |   (gravity, drift, noise)   |
                          +--------------+--------------+
                                         |
                                         v
                               +------------------+
                               |     Drone        |
                               | (Tello hardware) |
                               +------------------+
                                         |
                                         |  Raw telemetry
                                         v
                          +-------------------------------+
                          |        DroneInterface         |
                          |  - get_state()                |
                          |  - send_rc()                  |
                          +-------------------------------+
                                         |
                                         |  DroneState
                                         v
                          +-------------------------------+
                          |        StateEstimator         |
                          |  - altitude fusion            |
                          |  - body→world velocity        |
                          |  - yaw-rate estimation        |
                          |  - position integration       |
                          +-------------------------------+
                                         |
                                         |  EstimatedState
                                         v
                   +------------------------------------------------+
                   |                Error Computation               |
                   |                                                |
                   |  setpoint.x  - est.position.x  →  x_error      |
                   |  setpoint.y  - est.position.y  →  y_error      |
                   |  setpoint.z  - est.position.z  →  z_error      |
                   |  target_yaw  - est.attitude.yaw → yaw_error    |
                   +------------------------------------------------+
                                         |
                                         v
        +------------------+   +------------------+   +------------------+   +------------------+
        |     PID_X        |   |     PID_Y        |   |     PID_Z        |   |    PID_YAW       |
        |  pos → lr_cmd    |   |  pos → fb_cmd    |   | alt → ud_cmd     |   | yaw → yaw_cmd    |
        +------------------+   +------------------+   +------------------+   +------------------+
                 |                      |                      |                      |
                 |                      |                      |                      |
                 |                      |                      |                      |
                 |                      |                      |                      |
                 |                      |                      |                      |
                 |                      |                      |                      |
                 v                      v                      v                      v
        +------------------+   +------------------+   +------------------+   +------------------+
        | Velocity Damping |   | Velocity Damping |   |     (none)       |   | Yaw-rate Damping |
        |  lr -= k_v*vx    |   |  fb -= k_v*vy    |   |                  |   | yaw -= k_r*ψ_dot |
        +------------------+   +------------------+   +------------------+   +------------------+
                 \                      |                      |                      /
                  \                     |                      |                     /
                   \                    |                      |                    /
                    \                   |                      |                   /
                     \                  |                      |                  /
                      \                 |                      |                 /
                       \                |                      |                /
                        \               |                      |               /
                         \              |                      |              /
                          \             |                      |             /
                           \            |                      |            /
                            \           |                      |           /
                             v          v                      v          v
                               +---------------------------------------+
                               |           RC Command Mixer            |
                               |   lr_cmd, fb_cmd, ud_cmd, yaw_cmd     |
                               +---------------------------------------+
                                                |
                                                |  RC control signals
                                                v
                                       +------------------+
                                       |     Drone        |
                                       | (motors respond) |
                                       +------------------+
                                                |
                                                |  Physical motion
                                                v
                                       +------------------+
                                       |   New Sensor     |
                                       |     Readings     |
                                       +------------------+
                                                |
                                                v
                                      (loop repeats at ~25 Hz)
```