# Task 03 — Pitch Dynamics Modelling

## Objective
Characterise the Aero-2 pitch-axis dynamics from a driven response followed by free oscillation, and assess whether a second-order underdamped model describes the observed behaviour.

## Test approach
A 6 V input step was applied to the pitch/rotor system. The report records rotor-speed and pitch-angle responses while the input was active, followed by removal of the input at approximately 90 s. Once the rotor stopped, the pitch angle oscillated freely around approximately zero with decreasing amplitude.

## Observed behaviour
The pitch response was underdamped:
- The pitch angle rose and oscillated around approximately 0.5 rad while thrust was applied.
- After the motor voltage was removed, the pitch angle oscillated around 0 rad with a decaying amplitude.
- Peak spacing was described as nearly uniform, indicating a reasonably well-defined damped oscillation frequency.
- The report describes damping as small, with oscillations persisting for many cycles.

The report explains the non-zero pitch offset during powered operation as the result of constant rotor speed producing thrust and a moment that balances gravity and mechanical restoring torque.

## Model interpretation and limitations
The observed waveform was considered consistent with a linear second-order underdamped model for small pitch angles. The report states that the simulated response only roughly matched the hardware: oscillation frequency was close, but decay rate and steady offset differed. The hardware settled near approximately 0.04 rad rather than zero. Parameter error, unmodelled friction and a small static bias were identified as possible causes.

The report describes extracting natural frequency, damping ratio and steady-state pitch response for use in determining a thrust-gain parameter. It does not provide reliable numerical values for those parameters in the available results text, so they are intentionally not invented here.

## Engineering significance
This task demonstrates dynamic-response characterisation, interpretation of free oscillation, assessment of damping and recognition of the limitations of simplified linear models when compared with physical hardware.

## Tools and methods
- Step excitation and free-response testing
- Pitch-angle and rotor-speed measurement
- Underdamped second-order response interpretation
- Simulation-versus-hardware comparison
- Model discrepancy analysis

## Evidence to add
If available, add the pitch free-oscillation plot and the hardware-versus-simulation comparison. Include the test input/rotor-speed trace to show when excitation was removed.

## Source
Group report, Task 3: Modelling the Pitch Dynamics, printed page 15 (PDF page 16).
