# Task 05 — Rotor Speed Control

## Objective
Design and assess a PI controller for rotor-speed regulation using the first-order rotor model identified in Task 2. The design was evaluated against peak-time and percentage-overshoot requirements.

## Design basis
The controller was calculated using the rotor plant's identified steady-state gain and time constant:
- \(K=18.23\ \mathrm{(rad/s)/V}\)
- \(\tau=0.173\ \mathrm{s}\)

These plant parameters were used to calculate the proportional and integral controller gains. The report does not state the numerical PI gains in the available results text, so they are not reproduced here.

## Performance requirements and results
The reported design targets included:
- Peak time: 0.55 s
- Percentage overshoot: 7%

The simulated response:
- Reached its peak at approximately 0.52 s, meeting the 0.55 s peak-time target.
- Had approximately 7.7% peak overshoot, exceeding the 7% limit.

Therefore, the simulation met the peak-time requirement but did not meet the overshoot requirement.

## Hardware comparison
The report states that the physical Aero-2 response peaked slightly higher and dipped below the setpoint more than the simulated response. The report attributes the mismatch to effects not fully represented by the simple first-order model, including small errors in identified gain/time-constant parameters, noise, friction and saturation.

## Engineering significance
This task demonstrates use of an experimentally identified plant model to design a PI controller, assessment against explicit transient-response requirements and comparison of predicted performance with hardware behaviour. It is important to report the partial pass accurately: meeting peak time does not mean the controller met the complete specification.

## Tools and methods
- First-order plant model
- PI controller design
- Step/reference tracking
- Peak-time and percentage-overshoot assessment
- Simulation-to-hardware comparison

## Evidence to add
Add the rotor-speed-versus-time and motor-voltage-versus-time plots from the report, and include the original controller gains only if you can verify them from the project files.

## Source
Group report, Task 5: Rotor Speed Control, printed page 17 (PDF page 18).
