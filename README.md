# MPC-siso-cstr-study
Model Predictive Control study: SISO tuning (weights/horizon/constraints) and MPC weighting tradeoffs on a CSTR process.

# 🧠 Model Predictive Control (MPC): SISO Tuning + CSTR Weighting Study

This repository documents a coursework study on **Model Predictive Control (MPC)** in two applications:

- **Part A (SISO):** MPC tuning for setpoint tracking and disturbance rejection under input constraints  
- **Part B (CSTR):** Multi-variable MPC weight selection and tradeoffs for product concentration, reactor temperature, and volume under constraints

📄 Full report: `report/MPC_Coursework_Ben.pdf`

---

## Part A — MPC on a SISO System

### A1.1 Baseline behavior + weight tuning
Initial MPC settings produced persistent oscillations and poor convergence, with the manipulated input frequently saturating at constraints.

By retuning the cost function weights to:
- **u_weight = 1**
- **y_weight = 891.5**

setpoint tracking improved and the controller achieved **±2% settling time ≈ 7.8 s**, while reducing constraint hits.

### A1.2 Prediction horizon study
Increasing prediction horizon to **N = 9** significantly improved tracking and disturbance rejection:
- **±2% settling time ≈ 4.95 s**
Further increases in N did not provide meaningful improvement.

### A1.3 Saturation-avoidance condition
A weight ratio range was identified such that the manipulated input avoids saturation:
- **1 ≤ (y_weight / u_weight) ≤ 6.2**

### A1.4 Weight set for 10 s settling time
A tuning pair achieving **±2% settling time ≈ 10 s**:
- **y_weight = 1**
- **u_weight = 3.5**

### A1.5 Best tracking performance (minimum settling time)
The tuning pair that minimized setpoint tracking settling time:
- **y_weight = 474.8**
- **u_weight = 1**
- **±2% settling time ≈ 2.95 s**

### A2 — Robustness under plant-model mismatch
With plant mismatch, performance degraded significantly:
- Overshoot increased to **~62%**
- Settling time increased to **~15.05 s**
- Disturbance rejection worsened with persistent oscillations

Retuning improved performance:
- **y_weight = 141.3**
- **u_weight = 1**

---

## Part B — MPC on a Continuous Stirred Tank Reactor (CSTR)

### B1 No action when output weights are zero
When cost function weights on controlled outputs are set to **0**, the MPC takes no corrective action:
- manipulated variables remain constant
- outputs resemble open-loop behavior

### B2 Weight tradeoffs (concentration vs temperature vs volume)
- With moderate output weights, the controller can regulate **reactor temperature** via jacket flow, but **product concentration** remains far from setpoint.
- Increasing product concentration weight improves its steady-state slightly, but can compromise temperature regulation.
- Reducing volume weight allows output flow changes → increases residence time → improves conversion and product concentration.

Key insight:
> Product concentration is not directly actuated; MPC influences it indirectly via temperature and residence time.

### B3 Volume as constraint (not a setpoint)
Setting reactor volume weight to zero prioritizes other objectives:
- product concentration improves slightly
- reactor volume moves until it hits constraints
- manipulated flows become more aggressive

### B4 Prioritize product concentration tightly
By prioritizing concentration and relaxing temperature tracking (temperature weight = 0):
- product concentration tracks setpoint tightly
- temperature is allowed to float within constraints
- volume and flows adjust to maintain feasible residence time

---

## Report
- `report/MPC_Coursework_Ben.pdf`

---

## Tools / Concepts Demonstrated
- MPC cost function tuning (output vs input weights)
- Prediction horizon analysis
- Constraint handling and saturation effects
- Robustness to plant-model mismatch
- Multivariable tradeoffs in chemical process control (CSTR)

---

## Author
Ben Paul Richard
