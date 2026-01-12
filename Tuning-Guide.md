# **Tuning Guide**

This guide provides a structured, repeatable process for tuning the 3‑Axis PID Position Controller.

It explains how to tune each axis, how to diagnose symptoms, and how to use flight logs to refine gains.

The goal is to achieve a critically damped, stable hover with minimal drift and predictable behavior.

---

## **1. Tuning Philosophy**

Effective tuning follows these principles:

* Change **one variable at a time**
* Understand the **cause → effect** relationship
* Use **logs**, not intuition, to validate changes
* Tune **from the inside out** (Z → yaw → XY → damping)

This guide follows that order.

---

## **2. Pre‑Flight Setup**

Before tuning:

* Ensure the estimator is stable
* Verify the drone hovers reasonably
* Use a fresh battery
* Keep the test environment consistent
* Clear the area of obstacles

Consistency is essential for meaningful comparisons.

---

## **3. Recommended Tuning Order**

1. 	Z‑axis (altitude)
2. 	Yaw (heading)
3. 	X/Y position loops
4. 	Velocity damping
5. 	Integral terms
6. 	Final polish

Each stage builds on the previous one.

---

## **4. Tuning the Z‑Axis (Altitude)**

Altitude is the most sensitive axis due to:

* Tilt–thrust coupling
* Sensor noise
* Internal stabilization loops

### **4.1 Start with Integral Disabled**

Set:

* `ki=0`
* Moderate `kp` 
* Moderate `kd`

### **4.2 Increase `kp`** 

Increase until:

* Drone responds quickly
* No rapid oscillation
* No “pogo stick” behavior

If oscillation appears → reduce `kp`.

### **4.3 Increase `kd`**
 
Increase until:
* Oscillation is damped
* Altitude changes feel smooth

If response becomes sluggish → reduce `kd`.

### **4.4 Add a Small `ki`**
 
Add only enough to eliminate slow drift.

If you see:

* Slow oscillation → reduce `ki`
* Windup → tighten integral limits

### **4.5 Z‑Axis Symptoms and Fixes**


| Symptom            | Likely Cause      | Fix                        |
| :------------------: | :-----------------: | :--------------------------: |
| Rapid bouncing     | `kp` too high     | Reduce `kp`                |
| Slow oscillation   | `ki` too high     | Reduce `ki`                |
| Sluggish altitude  | `kd` too high     | Reduce `kd`                |
| Drops when tilting | XY too aggressive | Reduce XY gains or damping |

---

## **5. Tuning Yaw (Heading)**

Yaw must be stable before tuning XY, because yaw errors corrupt the body→world transform.

### **5.1 Disable Integral**

Yaw integral is rarely needed on Tello.

### **5.2 Increase `kp`**
 
Increase until:

* Drone holds heading firmly
* No overshoot
* No oscillation

### **5.3 Add `kd`**

Add derivative until:

* Heading corrections are smooth
* No wobble after turning

### **5.4 Yaw‑Rate Damping**

Yaw‑rate damping helps prevent overshoot:

```python
cmd_yaw = PID_yaw - yaw_rate_gain * yaw_rate
```

Increase until yaw feels stable.

### **5.5 Yaw Symptoms and Fixes**

| Symptom     | Likely Cause  | Fix           |
| :---------: | :-----------: | :-----------: |
| Slow Drift  | `kp` too low  | Increase `kp` |
| Oscillation | `kp` too high | Reduce `kp`   |
| Overshoot   | `kd` too low  | Increase `kd` |
| Sluggish    | `kd` too high | Reduce `kd`   |

---

## 6. Tuning X/Y Position Loops

Once Z and yaw are stable, tune horizontal position.

### **6.1 Disable Velocity Damping**

Set:

* `velocity_damping_gain = 0`

This isolates the PID behavior.

### **6.2 Increase `kp`**
 
Increase until:
* Drone corrects drift quickly
* No oscillation

### **6.3 Add `kd`**
 
Add derivative until:
* Corrections are smooth
* No overshoot
* No “hunting” around the setpoint

### **6.4 Add a Small `ki`**
 
Only if:
* Drone drifts slowly
* P and D alone cannot eliminate bias

Integral should be very small on Tello.

### **6.5 XY Symptoms and Fixes**

| Symptom     | Likely Cause                 | Fix                             |
| :---------: | :--------------------------: | :-----------------------------: |
| Slow Drift  | `kp` too low or `ki` too low | Increase `kp` or add small `ki` |
| Oscillation | `kp` too high                | Reduce `kp`                     |
| Wobble      | `kd` too low                 | Increase `kd`                   |
| Sluggish    | `kd` too high                | Reduce `kd`                     |

---

## **7. Tuning Velocity Damping**

Velocity damping acts like virtual drag:

```python
cmd_x = PID_x - damping_gain * vx
cmd_y = PID_y - damping_gain * vy
```

### **7.1 Start Low**

Begin with:

* `damping_gain = 5-8`
 	
### **7.2 Increase Until**

* Drift is minimized
* Hover feels “locked in”
* No Z‑axis oscillation

### **7.3 Watch for Altitude Coupling**

If Z oscillates during XY corrections:

* Damping is too high
* Reduce `damping_gain`

### **7.4 Damping Symptoms and Fixes**

| Symptom                    | Likely Cause     | Fix           |
| :------------------------: | :--------------: | :-----------: |
| Drifts                     | Damping too low  | Increase gain |
| Fights internal controller | Damping too high | Reduce gain   |
| Drops when tilting         | Damping too high | Reduce gain   |

---

## **8. Integral Tuning (All Axes)**

Integral is powerful but risky.

### **Guidelines**

* Use very small values
* Always use integral limits
* Add only after P and D are stable

### **Symptoms**

| Symptom          | Cause         | Fix               |
| :--------------: | :-----------: | :---------------: |
| Slow oscillation | `ki` too high | Reduce `ki`       |
| Drift            | `ki` too low  | Increase slightly |
| Sudden Jumps     | Windup        | Tighten limits    |

---

## **9. Using Logs to Tune**

Your logger records:

* Position
* Velocity
* Attitude
* PID outputs
* RC commands
* Raw sensor data

### **9.1 Look For**

* Oscillation frequency
* Overshoot magnitude
* Drift rate
* Velocity spikes
* Z‑axis coupling
* Yaw‑rate noise

### **9.2 Common Patterns**

| Pattern                      | Meaning                       |
| :--------------------------: | :---------------------------: |
| Sinusoidal oscillation       | `kp` too high or `kd` too low |
| Slow wave oscillation        | `ki` too high                 |
| Sharp spikes                 | D noise or estimator noise    |
| Drift with no correction     | `kp` too low or `ki` too low  |
| Z drops during XY correction | Damping too high              |

---

## **10. Final Polish**

Once all axes are stable:

* Re‑enable damping
* Re‑check Z stability
* Re‑check yaw stability
* Verify hover at multiple altitudes
* Test small disturbances
* Confirm logs show smooth behavior

---

## **11. Typical Gain Patterns for Tello**

These are common patterns (not universal):

* **Z‑axis:** higher D, moderate P, tiny I
* **Yaw:** high P, moderate D, zero I
* **XY:** moderate P, moderate D, tiny I
* **Damping:** 6–10 depending on environment
