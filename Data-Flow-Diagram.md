# Data Flow Diagram

This diagram focuses on what data moves where, not the control loop itself. It’s ideal for understanding how telemetry, estimates, and commands propagate.

```ASCII
                 +----------------------+
                 |   Drone Hardware     |
                 +----------+-----------+
                            |
                            | Telemetry (raw)
                            v
                 +----------------------+
                 |   DroneInterface     |
                 +----------+-----------+
                            |
                            | DroneState
                            v
                 +----------------------+
                 |   StateEstimator     |
                 +----------+-----------+
                            |
                            | EstimatedState
                            v
                 +----------------------+
                 |  Error Computation   |
                 +----------+-----------+
                            |
                            | Axis Errors
                            v
        +-------------------+-------------------+-------------------+
        |        PID_X      |       PID_Y       |      PID_Z        |
        +-------------------+-------------------+-------------------+
                            |
                            | PID Outputs
                            v
                 +----------------------+
                 |   Damping Logic      |
                 +----------+-----------+
                            |
                            | RC Commands
                            v
                 +----------------------+
                 |   DroneInterface     |
                 +----------+-----------+
                            |
                            | Motor Commands
                            v
                 +----------------------+
                 |   Drone Hardware     |
                 +----------------------+
```