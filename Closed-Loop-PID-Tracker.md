# Smart Demo: Closed-loop Control

PID Tracker: A drone that can operate on imperfect visual data stream. A closed-loop control implementation to enable autonomous adjustment in simple environment.

---
**[What is Closed-Loop Control](#what-is-closed-loop-control)**<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**[What is Closed-Loop Control](#what-is-closed-loop-control)**<br>
**[PID Tracker: Search and Track](#pid-tracker-search-and-track)**<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**[Systemic Overview](#systemic-overview)**<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**[System Flow Diagram](#system-flow-diagram)**<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**[Experimental Results](#experimental-results)**<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**[Possible Extensions](#possible-extensions)**<br>


## **What is Closed-Loop Control**

Electronic devices that automatically regulates a **process variable (system parameter that needs to be controlled)** to a **set point** (desire state & value for process variable) without human intervention. A sensor is used to regulate process variable to provide feedback to control system. Read more on Control Theory. 

![Smart%20Demo%20Closed-loop%20Control%200bc8a785bd254651bc699c97cf590518/Capture.png](Smart%20Demo%20Closed-loop%20Control%200bc8a785bd254651bc699c97cf590518/Capture.png)

1. Measure process variable with sensor and provide feedback to control system
2. Difference b/w process variable and set point is used by control system (compensator) to determine the desired actuator output to drive the system
3. Calculate Steady State Error - final difference between process variable and set point

### **What is PID (Proportional-Integral-Derivative)**

A proportional–integral–derivative controller (PID controller or three-term controller) is a control loop mechanism employing feedback that is widely used in industrial control systems and a variety of other applications requiring continuously modulated control.
In short:

- PID is a simple control mechanism widely used in the industry due to their robust performance on a wide range of operation.
- Consists of three basic coefficients: proportional, integral and derivative varied to obtain optimal response

![Smart%20Demo%20Closed-loop%20Control%200bc8a785bd254651bc699c97cf590518/Untitled.png](Smart%20Demo%20Closed-loop%20Control%200bc8a785bd254651bc699c97cf590518/Untitled.png)

Output signal depends only on the error term (difference between set-point and process variable)

1. **Proportional gain $K_p$** - determines the ratio of output response to the error signal. (I.e.: If error=10, a proportional gain of 5 implies $K_p=50$); Increasing $K_p$ implies increasing speed of control system response, but large value of $K_p$ might lead to oscillation and unstable system. 
2. **Integral Response $K_i$** - sums the error term over time, such that a momentary small error term will increase integral response over time. Used to drive the steady state error (final difference b/w process variable and set point) down to 0 ideally.  
3. **Derivative Response $K_d$** - causes the output to decrease if the process variable is increasing rapidly. Proportional to the rate of change of process variable. 
Determines how sensitivity the control system is to changes in the error term, thus increase speed of system response. Most practical control systems use small derivative time due to this variable being sensitive to noise in process variable signal. So a large derivative response in a noisy setting will lead to an unstable system.

>**Require Tuning of PID variables to obtain the optimal gains for P, I, and D to get an ideal response. This is one research area - to develop better tuning methods to improve transient performance of a system**

---

## PID Tracker Search and Track
Closed-loop control system with PID and object detection in trivial environment for person tracking and face tracking

GitHub Branch: [poc/closed_loop_demo](https://github.com/Ascend-Huawei/HiFly_Drone/blob/poc/closed_loop_demo/src/closed_loop/run.py)

### Systemic Overview

**Using CV (Object Detection) to search, track and follow target-of-interest (ToI)**

- **Search:** Stationary hover and rotation on YAW axis to view surrounding environment and seek ToI
- **Track:** Centralization of ToI to frame, adjustment is based on the difference between frame center (fixed point) and ToI's bounding box's center.
    - Follows ToI: Forward and Backward movement determined by the size of ToI's bbox area. If bbox area falls below a threshold (ToI getting further, execute forward motion to keep in range). If bbox area is too high (ToI getting closer, execute backward motion to maintain distance).

**State Management** is based on DecisionFilter. If majority of inference results over a set period of time (i.e.: 3s) returns no detection, then switch (maintain) into Search mode. On the other hand, if majority of inference returns presence of ToI, then switch (maintain) into Track mode.

### System Flow Diagram

![Smart%20Demo%20Closed-loop%20Control%200bc8a785bd254651bc699c97cf590518/closed_loop_flow_(1).png](Smart%20Demo%20Closed-loop%20Control%200bc8a785bd254651bc699c97cf590518/closed_loop_flow_(1).png)

### Experimental Results

- **Control Dimensions** - 4 dimensions that can be controlled to refine motion during flight
    1. forward & backward - adjusts distance between drone and target
    2. up & down - adjust elevation based on target
    3. left & right - this is not really necessary in a following or tracking application
    4. YAW - rotation in x, y plane

    Transitional motion mostly consists of forward & backward planar motion, with an exception when ToI exhibits sudden change in elevation (I.e.: person is going up the stairs) then up & down motion of drone is required to centralize ToI through changing altitude. 

    Rotational motion on YAW axis (left & right rotation for aircraft) is also important in order to consistent centralize and keep ToI in frame.

- **Drone stability** - stability issues induced by turbulence and other factors are accounted in monitoring process variables and tuning of PID variables.

    Each process variable has a corresponding setpoint (can be a range of value or fixed tuple). Process variable aims to converge to setpoint. Error value is calculated and signal is sent to adjust the drone accordingly. Setpoints and Process Variable ranges should be tuned for different applications. (For example: a higher Proportional and Derivative value may be needed if Person is running and drone needs faster response)

    ---

    Below are some observations from running the experiment under different PID values in different scenario for tracking. Each test run is 1 minute long after takeoff and the data is stored to visualize steady-state-graph afterwards.


    |   PID Trial Runs      |   PID Parameters  | Setpoint Area  | Application |  Run Description |
    |:-----------------------:|:-----------------:|:--------------:|:-----------:|:----------:|
    | test run 001  | [0.2, 0.2, 0.5] | [100,000, 200,000] | Person-Detection (sitting) | Drone unable to stabilitze and YAW angle fluctuates left and right under minimal target motion.
    | test run 002  | [0.2, 0.2, 0] | [100,000, 200,000] | Person-Detection (sitting) | Drone was able to stabilitze under minimal target motion.
    | test run 003  | [0.1, 0.1, 0.1] | [100,000, 200,000] | Person-Detection (sitting) | Drone was able to stabilitze under minimal target motion. More responsive than test_run_002 under movement
    | test run 004  | [0.1, 0.1, 0.1] | [150,000, 200,000] | Person-Detection (standing) | Drone was able to stabilitze under periodic motion. Setpoints need to be adjusted to compensate for different scenarios
    | test run 005  | [0.1, 0.1, 0.5] | [150,000, 200,000] | Person-Detection (standing) | Drone stabilitzed slower than previous runs under periodic motion. Sensitive to noise and minimal motion, high derivative value is not recommended.
    

<br>

### PID Tuning Conclusion for Simple Indoor Tracking

**YAW PID:** `pid = [0.1, 0.1, 0.1]` for stable YAW angle transition - low derivative contributes to less overshooting and faster stabilization for Person tracking+following and Face tracknig+following with a fixed setpoint.

**Up & Down PID:** Use the same PID values as YAW but applied a scale factor of 3 due to different scaling between motion and rotation on drone under a fixed setpoint.

**Forward & Backward:** Implemented manual motion control, no PID:

`setpoint_area = [150,000, 200,000]` for Person Tracking - this roughly translate to 1.5-2 meters between ToI and Drone

`setpoint_area = [20,000, 100,000]` for Face Tracking - roughly 1.5 meters between Face and Drone 

---

### Possible Extensions

- **State Manager** (DecisionFilter) - Better logic to decide when to perform a state switch. Perhaps instead of "Majority Rule", we can use "Last x% Frames in Queue" or "At least x% Presence". May also use third-party state machine library like ROS-Smach.
- **Search Mode** - Better searching implementation over the current one. Perhaps instead of hover rotation, a better implementation can be to tell the drone to go to location of last detected ToI. (But this requires knowledge of depth and localization)

