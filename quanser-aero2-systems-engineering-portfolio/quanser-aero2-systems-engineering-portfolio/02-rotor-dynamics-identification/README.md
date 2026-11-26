# Task 02 — Rotor Dynamics Identification

## Objective
Identify a first-order dynamic model for the Aero-2 rotor by applying a step voltage to the motor and measuring the rotor-speed response.

## Identification method
The report uses the standard first-order transfer function:

\[
G(s)=\frac{Y(s)}{U(s)}=\frac{K}{\tau s+1}
\]

The time constant \(\tau\) is measured from the time at which the input step is applied to the time at which the output reaches 63.2% of its total change. The steady-state gain \(K\) is calculated as the change in output divided by the step-input amplitude.

## Identified parameters
For the reported 12 V step test:
- Step application time: \(t_0=1.000\ \mathrm{s}\)
- 63.2% response time: \(t_1=1.173\ \mathrm{s}\)
- Time constant: \(\tau=t_1-t_0=0.173\ \mathrm{s}\)
- Change in rotor speed: \(\Delta y=218.76\ \mathrm{rad/s}\)
- Input step amplitude: \(\Delta u=12\ \mathrm{V}\)
- Steady-state gain: \(K=\Delta y/\Delta u=18.23\ \mathrm{(rad/s)/V}\)

The resulting transfer function is:

\[
\boxed{G(s)=\frac{18.23}{0.173s+1}}
\]

## Validation and stability discussion
The report compares the identified model with the measured Aero-2 response. The measured speed rises after the 12 V step at approximately 1 s and settles at around 220 rad/s. The measured and simulated traces are reported to be closely aligned, with a small measured overshoot.

The report interprets the positive, finite time constant and smooth, convergent response as evidence of stable rotor behaviour. The observed response showed no sustained oscillation or divergence.

## Engineering significance
This task demonstrates experimental system identification, extraction of model parameters from transient data, transfer-function construction and validation against physical measurements. The resulting low-order model provides a basis for subsequent controller design.

## Tools and methods
- Step-response testing
- 63.2% time-constant method
- Steady-state gain calculation
- First-order transfer function
- Simulation-versus-hardware validation
- Stability interpretation

## Evidence to add
Add the measured/simulated 12 V step response and the applied motor-voltage plot if the original figures or source data are available and cleared for sharing.

## Source
Group report, Task 2: Modelling the Rotor Dynamics, printed pages 13–14 (PDF pages 14–16).
