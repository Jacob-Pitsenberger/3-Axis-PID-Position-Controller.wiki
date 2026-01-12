# **How the Estimator Works**

Below is the full page content, ready to paste into your Wiki.

---

# **How the State Estimator Works**

The State Estimator converts raw Tello telemetry into a stable, world‑frame state suitable for PID control.  
It performs four core functions:

1. **Altitude fusion**  
2. **Body‑to‑world velocity transformation**  
3. **Horizontal position integration**  
4. **Yaw‑rate estimation and filtering**

The diagram below shows the full estimator pipeline.

---

## **Estimator Data Flow Diagram**

```
                         +---------------------------+
                         |       Drone Sensors       |
                         |  (ToF, barometer, IMU)    |
                         +-------------+-------------+
                                       |
                                       | Raw DroneState
                                       v
                         +---------------------------+
                         |     StateEstimator        |
                         +-------------+-------------+
                                       |
                                       |
        +------------------------------+------------------------------+
        |                              |                              |
        v                              v                              v
+------------------+        +------------------------+      +----------------------+
| Altitude Fusion  |        | Body→World Transform   |      | Yaw-Rate Estimation  |
| - ToF, baro,     |        | - Rotate vgx/vgy by    |      | - Numerical diff     |
|   height blend   |        |   yaw                  |      | - Wrap correction    |
| - Complementary  |        | - Convert dm/s→m/s     |      | - Low-pass filter    |
+------------------+        +------------------------+      +----------------------+
        |                              |                              |
        |                              |                              |
        v                              v                              v
+------------------+        +------------------------+      +----------------------+
|  z (altitude)    |        | vx_w, vy_w, vz_w       |      | yaw_rate (deg/s)     |
+------------------+        +------------------------+      +----------------------+
                                       |
                                       |  + integrated x,y position
                                       v
                         +---------------------------+
                         |     EstimatedState        |
                         |  position[x,y,z]          |
                         |  velocity[vx,vy,vz]       |
                         |  attitude[pitch,roll,yaw] |
                         |  angular_velocity[...]    |
                         +---------------------------+
```

---

## **1. Altitude Fusion**

Tello provides three altitude sources:

- **ToF** — accurate near ground  
- **Height** — stable but quantized  
- **Barometer** — smooth but drifts  

The estimator:

1. Converts all to meters  
2. Subtracts baselines captured at takeoff  
3. Computes a weighted blend  
4. Applies a complementary filter for smoothing  

This produces a stable, low‑noise `z` estimate.

---

## **2. Body‑to‑World Velocity Transform**

Tello reports velocity in **body frame** (forward/right/up).  
The estimator rotates it into **world frame** using yaw:

$$
v_x = v_{bx}\cos(\psi) - v_{by}\sin(\psi)
$$
$$
v_y = v_{bx}\sin(\psi) + v_{by}\cos(\psi)
$$

This ensures X/Y PID loops operate in a fixed global frame.

---

## **3. Horizontal Position Integration**

Since Tello has no global position sensing, the estimator integrates velocity:

$$
x_{t+1} = x_t + v_x \cdot dt
$$
$$
y_{t+1} = y_t + v_y \cdot dt
$$

This yields a drift‑prone but usable relative position estimate for hover control.

---

## **4. Yaw‑Rate Estimation**

Tello does not expose gyro data.  
The estimator computes yaw‑rate numerically:

1. Compute yaw difference  
2. Correct wrap‑around  
3. Divide by `dt`  
4. Apply low‑pass filtering  

This provides a stable yaw‑rate signal for yaw damping.

---

## **Summary**

The estimator provides the controller with:

- Stable altitude  
- Drift‑reduced velocity  
- Relative position  
- Filtered yaw‑rate  

These signals are essential for smooth, stable PID hover control.
