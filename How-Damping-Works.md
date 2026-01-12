# **How Damping Works**

Damping is the mechanism that prevents drift, overshoot, and oscillation in the hover controller.  
Your system uses two forms:

1. **Velocity damping** (X/Y axes)  
2. **Yaw‑rate damping** (yaw axis)

Both act as “virtual drag,” stabilizing motion without fighting the PID loops.

---

## **Damping Flow Diagram**

```
                     +---------------------------+
                     |     EstimatedState        |
                     |  vx, vy, yaw_rate         |
                     +-------------+-------------+
                                   |
                                   |
        +--------------------------+---------------------------+
        |                          |                           |
        v                          v                           v
+------------------+    +------------------+        +----------------------+
| PID_X Output     |    | PID_Y Output     |        | PID_YAW Output       |
| (lr_cmd_raw)     |    | (fb_cmd_raw)     |        | (yaw_cmd_raw)        |
+------------------+    +------------------+        +----------------------+
        |                          |                           |
        |                          |                           |
        v                          v                           v
+------------------+    +------------------+        +----------------------+
| Velocity Damping |    | Velocity Damping |        | Yaw-Rate Damping     |
| lr -= k_v * vx   |    | fb -= k_v * vy   |        | yaw -= k_r * ψ_dot   |
+------------------+    +------------------+        +----------------------+
        |                          |                           |
        +------------+-------------+-------------+-------------+
                     |                           |
                     v                           v
               +---------------------------+------------------+
               |         RC Command Mixer (lr, fb, ud, yaw)   |
               +---------------------------+------------------+
                                   |
                                   v
                           +---------------+
                           |     Drone     |
                           +---------------+
```

---

# **1. Velocity Damping (X/Y Axes)**

Velocity damping reduces drift and overshoot by subtracting a scaled velocity term from the PID output:

```
lr_cmd = PID_x - damping_gain * vx
fb_cmd = PID_y - damping_gain * vy
```

### **What it does**
- Acts like aerodynamic drag  
- Prevents drift buildup  
- Smooths corrections  
- Reduces overshoot  

### **If damping is too low**
- Drone drifts  
- XY corrections overshoot  
- Hover feels “loose”  

### **If damping is too high**
- Drone fights its own motion  
- Z‑axis oscillates during tilt  
- Hover feels “sticky”  

---

# **2. Yaw‑Rate Damping**

Yaw‑rate damping stabilizes heading by subtracting a scaled yaw‑rate term:

```
yaw_cmd = PID_yaw - yaw_damping_gain * yaw_rate
```

### **What it does**
- Prevents yaw overshoot  
- Reduces oscillation  
- Stabilizes heading during disturbances  

### **If damping is too low**
- Yaw oscillates  
- Heading drifts  

### **If damping is too high**
- Yaw becomes sluggish  
- Controller fights estimator noise  

---

# **3. Why Damping Is Essential on Tello**

Tello has:

- No gyro access  
- No true position sensing  
- Internal stabilization loops  
- Noisy velocity estimates  

Damping compensates for these limitations by:

- Reducing reliance on noisy derivative terms  
- Preventing drift from accumulating  
- Keeping the controller from over‑correcting  
- Making hover behavior smooth and predictable  

---

# **Summary**

Damping is the stabilizing layer that sits on top of the PID loops:

- **Velocity damping** stabilizes X/Y motion  
- **Yaw‑rate damping** stabilizes heading  
- Both reduce oscillation and drift  
- Both prevent the controller from fighting the drone’s internal stabilization  

Together, they make the hover controller feel “locked in” and smooth.
