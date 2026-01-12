# **3‑Axis PID Position Controller — Architecture Overview**

This document provides a high‑level overview of the software architecture for the **3‑Axis PID Position Controller** project.  
It describes the project structure, the purpose of each module, and how data flows through the system during flight.

---

## **📦 Project Structure**

The project is organized into five primary packages:

- **control** — Core PID logic and control‑related utilities  
- **pid** — Axis‑specific PID controller instances  
- **controller** — Main control loop and state estimation  
- **drone** — Hardware abstraction layer for the Tello drone  
- **utils** — Shared utilities for configuration, filtering, transforms, and logging  

```
3-Axis-PID-Position-Controller/
│
├── main.py
├── config/
│   └── pid_config.json
│
├── control/
│   └── pid/
│       ├── pid_base.py
│       ├── pid_x.py
│       ├── pid_y.py
│       ├── pid_z.py
│       └── pid_yaw.py
│
├── controller/
│   ├── controller.py
│   └── state_estimator.py
│
├── drone/
│   ├── drone_interface.py
│   └── drone_state.py
│
└── utils/
    ├── config_loader.py
    ├── filters.py
    ├── logger.py
    └── transforms.py
```

---

## **High‑Level System Architecture Diagram**

This diagram shows how the entire software system fits together — packages, modules, and data flow — without going into control‑loop detail.

```ASCII
+-------------------------------------------------------------+
|                    3-Axis PID Position Controller           |
+-------------------------------------------------------------+
|                                                             |
|  +-------------------+       +---------------------------+  |
|  |     main.py       | ----> |     Controller Loop       |  |
|  | (entry point)     |       |  (controller/controller)  |  |
|  +-------------------+       +---------------------------+  |
|                                                             |
|                                                             |
|  +-------------------+       +---------------------------+  |
|  |   DroneInterface  | <---- |   RC Commands (lr,fb,ud)  |  |
|  | (drone/drone_*)   | ----> |   Sensor Requests         |  |
|  +-------------------+       +---------------------------+  |
|                                                             |
|                                                             |
|  +-------------------+       +---------------------------+  |
|  |  StateEstimator   | <---- |  Raw DroneState           |  |
|  | (controller/...)  | ----> |  EstimatedState           |  |
|  +-------------------+       +---------------------------+  |
|                                                             |
|                                                             |
|  +-------------------------------------------------------+  |
|  |                       PID Layer                       |  |
|  |  pid_x   pid_y   pid_z   pid_yaw  (control/pid/*)     |  |
|  +-------------------------------------------------------+  |
|                                                             |
|                                                             |
|  +-------------------+       +---------------------------+  |
|  |   utils/*         | ----> | config, filters, logging  |  |
|  +-------------------+       +---------------------------+  |
|                                                             |
+-------------------------------------------------------------+
```

---

## **File‑by‑File Descriptions**

### **Top‑Level**
- **`main.py`** — Serves as the entry point of the system, initializing the drone interface and launching the 3‑axis PID controller’s main control loop.

---

## **⚙️ Configuration**
- **`config/pid_config.json`** — Defines all PID controller parameters for the X, Y, Z, and yaw axes, including gains, output limits, integral bounds, and derivative filtering settings used by the control loop.

---

## **🧠 Control Logic (PID Layer)**

### **Base PID Implementation**
- **`control/pid/pid_base.py`** — Implements the generic PID controller used across all axes, providing proportional–integral–derivative computation with anti‑windup, derivative filtering, and output clamping.

### **Axis‑Specific PID Controllers**
- **`control/pid/pid_x.py`** — Instantiates a preconfigured PID controller for X‑axis position control by loading its tuning parameters from `pid_config.json`.
- **`control/pid/pid_y.py`** — Instantiates a preconfigured PID controller for Y‑axis position control using the tuning parameters defined in `pid_config.json`.
- **`control/pid/pid_z.py`** — Instantiates a preconfigured PID controller for Z‑axis altitude control, pulling its gains and limits from `pid_config.json`.
- **`control/pid/pid_yaw.py`** — Instantiates a preconfigured PID controller for yaw heading control based on the configuration values in `pid_config.json`.

---

## **🧭 Control Loop & State Estimation**

### **Main Controller**
- **`controller/controller.py`** — Implements the main 3‑axis position‑hold control loop, coordinating sensor updates, state estimation, PID computation, damping logic, RC command output, logging, and loop‑rate timing.

### **State Estimator**
- **`controller/state_estimator.py`** — Converts raw drone telemetry into a filtered world‑frame state by fusing altitude sensors, integrating horizontal motion, transforming body‑frame velocities, and numerically estimating yaw‑rate for use by the PID controller.

---

## **🚁 Drone Hardware Abstraction**

- **`drone/drone_interface.py`** — Provides a hardware‑abstraction layer over the Tello SDK, exposing a clean API for connecting, commanding flight, retrieving telemetry, and sending RC control signals to the controller.
- **`drone/drone_state.py`** — Defines the structured telemetry container used throughout the system, encapsulating orientation, velocity, altitude sensors, acceleration, and battery data from the drone.

---

## **🔧 Utilities**

- **`utils/config_loader.py`** — Loads PID tuning parameters from `pid_config.json` and provides them to the controller and PID modules.
- **`utils/filters.py`** — Provides reusable filtering utilities—including low‑pass, EMA, complementary filtering, and derivative smoothing—for stabilizing noisy sensor and control signals.
- **`utils/logger.py`** — Implements a lightweight CSV logger that records structured control‑loop data at high frequency for later analysis and tuning.
- **`utils/transforms.py`** — Converts body‑frame velocity measurements into world‑frame coordinates using yaw‑based rotation and unit conversion.

---

## **🔄 High‑Level Data Flow**

```
        +------------------+
        |   Drone (SDK)    |
        +------------------+
                 |
                 v
        +------------------+
        |  DroneInterface  |
        +------------------+
                 |
                 v
        +------------------+
        |  DroneState      |
        +------------------+
                 |
                 v
        +------------------+
        | StateEstimator   |
        |  - sensor fusion |
        |  - world-frame   |
        |  - yaw-rate est. |
        +------------------+
                 |
                 v
        +------------------+
        | PID Controllers  |
        | X / Y / Z / Yaw  |
        +------------------+
                 |
                 v
        +------------------+
        |  Controller Loop |
        |  - damping       |
        |  - RC commands   |
        |  - logging       |
        +------------------+
                 |
                 v
        +------------------+
        |  DroneInterface  |
        |   send_rc()      |
        +------------------+
```

