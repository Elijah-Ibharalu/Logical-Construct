# Boolean Gating & Concurrence Logic Model (Simulink)

This project implements a **Simulink-based decision logic model** that converts multiple pulse-based inputs into Boolean states and evaluates conditional concurrence for safety-critical command authorisation.

---

## Overview

The model accepts **three pulse signals** and performs the following operations:

- Converts each pulse input into a Boolean state
- Detects **concurrent activity** between the first two inputs
- Allows the third input to act as an **independent override**
- Outputs a final **Boolean decision signal** based on the defined logic

The architecture is designed to be deterministic, interpretable, and suitable for safety-critical logic validation.

---

## Motivating Use Case

A representative application is a **satellite de-orbit authorisation sequence** where:

- Commands must be **independently authenticated** from two geographically separated ground stations
- Single-point failure is eliminated through logical concurrence
- **True simultaneity is not assumed**

Instead of relying on overlapping pulses, the model supports:
- **Time-tagged command validation**
- A defined **concurrence window** that accounts for propagation delay and inter-station latency

This reflects realistic command-and-control constraints in space systems.

---

## Key Concepts Demonstrated

- Pulse-to-Boolean state conversion  
- Logical concurrence vs. signal simultaneity  
- Override logic handling  
- Model-based validation of safety-critical decisions  

---

## Tools

- MATLAB  
- Simulink  

---

## Notes

This model is intended for **concept validation and architectural exploration** and does not represent an operational flight system.
