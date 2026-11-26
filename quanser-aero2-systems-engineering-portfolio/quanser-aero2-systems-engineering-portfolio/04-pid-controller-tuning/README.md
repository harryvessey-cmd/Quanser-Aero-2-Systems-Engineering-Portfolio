# Task 04 — Qualitative PID Controller Tuning

## Objective
Explore how proportional, integral and derivative gains affect pitch tracking when the Aero-2 is required to follow a square-wave reference.

## Tuning approach and observations

### Proportional action
The derivative and integral terms were initially neglected while proportional gain \(K_p\) was varied from 0 to 15.
- Low proportional gain produced a slow response that could not track the command wave accurately.
- Increasing proportional gain increased response speed, but also increased overshoot.
- A proportional-only controller left significant steady-state error and overshoot.

### Derivative action
With \(K_p=15\), derivative gain \(K_d\) was varied from 0 to 10. The report describes increasing derivative action as increasing damping and reducing overshoot. It also notes that derivative action was susceptible to measurement noise and did not eliminate steady-state error.

### Integral action
Integral gain was then varied from 0 to 10 to reduce steady-state error. Large integral gain without sufficient derivative damping produced large oscillations and integral wind-up, increasing overshoot and settling time. With derivative action present, the minimum integral gain needed to eliminate steady-state error produced a response described as near-critical.

## Engineering interpretation
The exercise demonstrates the practical trade-offs between tracking speed, damping and steady-state accuracy:
- Proportional action drives response speed but can increase overshoot.
- Derivative action adds damping but can amplify the effects of noisy measurements.
- Integral action reduces persistent offset but can accumulate excessively and cause wind-up.

The report's observations show why controller tuning must consider the complete response rather than optimising one metric in isolation.

## Tools and methods
- PID gain variation
- Square-wave reference tracking
- Qualitative transient-response assessment
- Overshoot, damping and steady-state error observations
- Identification of integral wind-up and noise sensitivity

## Evidence to add
Add the square-wave reference and measured pitch response from the report if the original plot is available and approved for publication. A further independent extension could document a controlled tuning study with recorded gain values and measured performance metrics, but label that as new work rather than a result from the original report.

## Source
Group report, Task 4: Qualitative PID Tuning, printed pages 16–17 (PDF pages 17–18).
