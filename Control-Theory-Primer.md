# **Control Theory Primer**

This primer provides the theoretical foundation behind the 3‑Axis PID Position Controller.  
It explains the control concepts, mathematical relationships, and physical behaviors that shape how the drone responds to commands and disturbances.

The goal is to give you a deep, intuitive understanding of:

- How PID control works  
- Why damping is essential  
- How tilt affects altitude  
- How estimator errors propagate  
- Why Tello‑class drones behave differently from traditional flight controllers  

This knowledge will make future tuning faster, more predictable, and more systematic.

---

# **1. Fundamentals of Feedback Control**

A feedback controller continuously compares:

- **Setpoint** — the desired state  
- **Measurement** — the current state  

The difference between them is the **error**:

$$
e(t) = setpoint - measurement
$$

The controller’s job is to drive this error toward zero.

PID control is the most widely used feedback method in robotics because it is:

- Simple  
- Robust  
- Interpretable  
- Effective for a wide range of systems  

---

# **2. PID Control Theory**

A PID controller computes its output as the sum of three terms:

$$
u(t) = P(t) + I(t) + D(t)
$$

Each term addresses a different aspect of system behavior.

---

## **2.1 Proportional Term (P)**

$$
P = k_p \cdot e(t)
$$

- Provides immediate correction  
- Larger error → stronger correction  
- Too low → sluggish  
- Too high → oscillation  

**Intuition:**  
P is the “muscle” of the controller.

---

## **2.2 Integral Term (I)**

$$
I = k_i \int e(t) \, dt
$$

- Accumulates error over time  
- Eliminates steady‑state drift  
- Compensates for biases (e.g., sensor offsets, wind)  

**Risks:**  
- Too high → slow oscillations  
- Too low → persistent drift  
- Without clamping → runaway windup  

**Intuition:**  
I is the “memory” of the controller.

---

## **2.3 Derivative Term (D)**

$$
D = k_d \frac{d}{dt} e(t)
$$

- Predicts future error  
- Dampens oscillations  
- Reduces overshoot  

**Challenges:**  
- Very sensitive to noise  
- Must be filtered (your implementation uses exponential smoothing)

**Intuition:**  
D is the “stability” term.

---

# **3. Why PID Alone Is Not Enough for Drones**

Multirotor drones are **underactuated**, **nonlinear**, and **coupled** systems.

Key challenges:

### **3.1 Tilt–Altitude Coupling**
When the drone tilts to correct X/Y position:

- Some vertical thrust becomes horizontal  
- Vertical thrust decreases  
- Drone loses altitude unless compensated  

This is why your Z‑axis PID must be tuned carefully and why aggressive X/Y corrections cause Z oscillation.

---

### **3.2 Velocity–Position Coupling**
Position error produces velocity.  
Velocity produces more position error.  
This can create a feedback loop that amplifies drift.

This is why **velocity damping** is essential.

---

### **3.3 Yaw–Position Coupling**
If yaw drifts:

- Body‑frame velocity no longer aligns with world‑frame axes  
- X/Y control becomes misaligned  
- Drone drifts diagonally even if PIDs are correct  

This is why you lock yaw at takeoff and apply yaw‑rate damping.

---

# **4. Damping Theory**

Damping is any mechanism that reduces oscillation or drift.

Your system uses two forms:

---

## **4.1 Velocity Damping (Feed‑Forward D‑on‑Velocity)**

$$
cmd_x = PID_x - k_v \cdot v_x
$$

This acts like **virtual drag**:

- Reduces drift  
- Prevents overshoot  
- Stabilizes hover  

If too high:

- Fights the drone’s internal stabilization  
- Causes altitude loss during tilt  
- Makes motion “sticky”  

If too low:

- Drone drifts  
- PID must work harder  
- Oscillations increase  

---

## **4.2 Yaw‑Rate Damping**

$$
cmd_{yaw} = PID_{yaw} - k_{yr} \cdot \dot{\psi}
$$

This prevents:

- Yaw overshoot  
- Slow oscillations  
- Heading drift  

Yaw‑rate damping is especially important because Tello does **not** expose gyro data; your estimator computes yaw‑rate numerically, which is noisier.

---

# **5. State Estimation Theory**

A controller is only as good as its measurements.

Your estimator performs:

- Sensor fusion  
- Coordinate transformation  
- Numerical differentiation  
- Integration  

Each step introduces potential error.

---

## **5.1 Sensor Fusion**

Combining ToF, barometer, and height reduces:

- Noise  
- Drift  
- Quantization  

Complementary filtering blends fast and slow sensors:

$$
z = \alpha z_{fast} + (1-\alpha) z_{slow}
$$

This yields a stable altitude estimate.

---

## **5.2 Velocity Transformation**

Body‑frame → world‑frame conversion is essential:

- PID loops operate in world frame  
- Drone moves in body frame  

Yaw errors directly corrupt this transform.

---

## **5.3 Integration Drift**

Integrating velocity to get position always accumulates error.

This is why:

- X/Y position is relative, not absolute  
- Long‑term drift is expected  
- Velocity damping is critical  

---

# **6. Stability Concepts**

Understanding stability helps explain tuning behavior.

---

## **6.1 Underdamped System**
- Oscillates  
- Responds quickly  
- Risk of overshoot  

Often caused by:

- High P  
- Low D  
- Low damping gain  

---

## **6.2 Overdamped System**
- Slow  
- Sluggish  
- Resistant to drift  

Often caused by:

- High D  
- High damping gain  
- Low P  

---

## **6.3 Critically Damped System**
- Fastest response without overshoot  
- Ideal for hover control  

This is the tuning sweet spot.

---

# **7. Why Tello‑Class Drones Are Special**

Tello has:

- Internal stabilization loops  
- Hidden filtering  
- Limited sensor accuracy  
- No gyro access  
- Quantized height data  
- No true position sensing  

This means:

- Your controller must “play nice” with the internal controller  
- Gains must be lower than on a real flight controller  
- Damping is essential  
- Estimator noise must be filtered  
- Z‑axis tuning is the hardest part  

---

# **8. Putting It All Together**

Your controller stabilizes the drone by:

1. Estimating world‑frame state  
2. Computing PID corrections  
3. Applying damping  
4. Sending RC commands  
5. Logging data  
6. Repeating at 25 Hz  

The system works because:

- PID handles error  
- Damping handles drift  
- Estimator handles noise  
- Controller handles timing  

Understanding these interactions is the key to successful tuning.

