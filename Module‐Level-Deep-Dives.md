# **Module‑Level Deep Dives**

This page provides an in‑depth look at the internal logic, algorithms, and responsibilities of each major module in the 3‑Axis PID Position Controller.  
Where the **Architecture Overview** explains *what* each module does, this page explains *how* it does it.

---

# **1. PID Controller Deep Dive**

The PID subsystem is responsible for generating corrective control commands that drive the drone toward its desired position and heading.  
It consists of:

- A generic PID implementation (`pid_base.py`)
- Four axis‑specific controllers (`pid_x`, `pid_y`, `pid_z`, `pid_yaw`)
- Configuration loaded from `pid_config.json`

---

## **1.1 PID Base Class (`pid_base.py`)**

### **Purpose**
Implements a robust PID controller with:

- Proportional, integral, and derivative terms  
- Anti‑windup via integral clamping  
- Derivative filtering to reduce noise  
- Output clamping to respect RC command limits  

### **Key Mechanics**

#### **Proportional Term**
$$
P = k_p \cdot (setpoint - measurement)
$$

Provides immediate correction proportional to error.

#### **Integral Term**
Accumulates error over time to eliminate steady‑state bias.

- Integrated only when `dt > 0`
- Clamped to `integral_limits` to prevent runaway windup
- Scaled by `k_i`

#### **Derivative Term**
Estimates the rate of change of error.

- Computed as $(error - prev_error) / dt$
- Smoothed using exponential filtering:

$$
d_{filtered} = \alpha d_{raw} + (1-\alpha) d_{prev}
$$

This prevents noise spikes from causing violent corrections.

#### **Output Clamping**
Final output is constrained to `output_limits` to ensure safe RC values.

---

## **1.2 Axis‑Specific PID Modules**

Each axis module (`pid_x`, `pid_y`, `pid_z`, `pid_yaw`) simply:

1. Loads its configuration from `pid_config.json`
2. Instantiates a `PID` object with those parameters

This design allows:

- Centralized tuning  
- Hot‑swapping gains without modifying code  
- Consistent behavior across axes  

---

# **2. State Estimator Deep Dive (`state_estimator.py`)**

The state estimator converts raw Tello telemetry into a stable, world‑frame state suitable for PID control.

---

## **2.1 Responsibilities**

- Fuse multiple altitude sensors  
- Convert body‑frame velocities to world‑frame  
- Integrate horizontal position  
- Estimate yaw‑rate numerically  
- Smooth noisy signals  

---

## **2.2 Altitude Fusion**

Tello provides three altitude sources:

- **ToF** — accurate near the ground  
- **Height** — stable but quantized  
- **Barometer** — smooth but drifts  

The estimator:

1. Converts all to meters  
2. Subtracts baselines captured at takeoff  
3. Computes a weighted blend:
   - 50% ToF  
   - 30% height  
   - 20% barometer  
4. Applies a complementary filter for smoothing

This produces a stable `z` estimate with minimal noise.

---

## **2.3 Horizontal Position Integration**

Tello does not provide global position.  
The estimator integrates world‑frame velocity:

$$
\begin{aligned}
x_{t+1} = x_t + v_x \cdot dt \\
y_{t+1} = y_t + v_y \cdot dt
\end{aligned}
$$

This yields drift‑prone but usable relative position estimates for hover control.

---

## **2.4 Body‑to‑World Velocity Transform**

Velocity is reported in body frame (forward/right/up).  
The estimator rotates it into world frame using yaw:

$$
\begin{aligned}
v_x &= v_{bx}\cos(\psi) - v_{by}\sin(\psi) \\
v_y &= v_{bx}\sin(\psi) + v_{by}\cos(\psi)
\end{aligned}
$$

This ensures X/Y PID loops operate in a fixed global frame.

---

## **2.5 Yaw‑Rate Estimation**

Tello does not expose gyro data.  
The estimator computes yaw‑rate numerically:

1. Compute yaw difference  
2. Correct for wrap‑around  
3. Divide by `dt`  
4. Apply low‑pass filtering

This provides a stable yaw‑rate signal for damping.

---

# **3. Controller Deep Dive (`controller.py`)**

The controller orchestrates the entire control loop at ~25 Hz.

---

## **3.1 Control Loop Steps**

### **1. Read raw telemetry**
`drone.get_state()` returns a `DroneState` object.

### **2. Estimate world‑frame state**
`state_estimator.estimate()` produces:

- Position  
- Velocity  
- Attitude  
- Angular velocity  

### **3. Compute PID corrections**
- X/Y: position error minus velocity damping  
- Z: altitude error  
- Yaw: heading error plus yaw‑rate damping  

### **4. Log data**
Every N iterations, a structured row is written to CSV.

### **5. Send RC commands**
`drone.send_rc(lr, fb, ud, yaw)` applies the corrections.

### **6. Maintain loop timing**
Sleep to maintain a consistent 25 Hz loop.

---

## **3.2 Velocity Damping (Feed‑Forward)**

A D‑on‑velocity term reduces drift:

$$
cmd_x = PID_x - k_v \cdot v_x
$$

This acts like aerodynamic drag, stabilizing hover.

---

## **3.3 Yaw‑Rate Damping**

Yaw corrections are softened using:

$$
cmd_{yaw} = PID_{yaw} - k_{yr} \cdot \dot{\psi}
$$

This prevents overshoot and oscillation.

---

# **4. Drone Interface Deep Dive (`drone_interface.py`)**

This module abstracts away the Tello SDK.

### **Responsibilities**

- Connect to drone  
- Takeoff / land  
- Retrieve telemetry  
- Send RC commands  
- Provide a consistent API to the controller  

This ensures the rest of the system is drone‑agnostic.

---

# **5. Utilities Deep Dive (`utils/`)**

### **config_loader.py**
Loads PID configuration from JSON.

### **filters.py**
Reusable filters for smoothing noisy signals.

### **logger.py**
High‑frequency CSV logger for flight analysis.

### **transforms.py**
Converts body‑frame velocities to world‑frame.
