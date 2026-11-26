# Quanser Aero-2: Systems Modelling, Identification and Control

A systems-engineering portfolio based on a university control-engineering group laboratory project involving the Quanser Aero-2 platform in a one-degree-of-freedom (pitch) configuration.

The work covered physical-system modelling, system identification, dynamic-response analysis, controller tuning, simulation, and validation against real hardware using MATLAB, Simulink and QUARC real-time software.

> **Project context and attribution:** This portfolio is a structured technical summary of the group laboratory report *The Modelling and Controlling of the Quanser Aero-2* (lab session: 28 October 2025; report dated 11 November 2025). The original report states that all group members contributed equally during the laboratory session. Report-writing sections were allocated between the group members. Do not present the entire group project as an individually delivered project. Update the contribution statement below to accurately describe your own work before publishing.

## Project overview

The Aero-2 was operated in a 1-DOF pitch configuration. Motor voltage drives rotor speed; rotor thrust then produces a moment about the pitch axis. The project treated the system as two interconnected subsystems:

1. **Actuator / rotor subsystem:** DC motor and propeller dynamics, mapping motor voltage to rotor angular speed.
2. **Pitch subsystem:** thrust-induced torque and the resulting body pitch response.

The project developed and assessed models for these subsystems, then used them to design and test PI/PID control strategies.

## Project tasks

| Task | Summary | Key result |
|---|---|---|
| [01 – System block-diagram modelling](01-system-modelling/README.md) | Derived a thruster model and compared simulated and measured rotor-speed responses at 5, 10 and 15 V. | The model captured the main response, with deviations associated with motor temperature/resistance and hardware-model mismatch. |
| [02 – Rotor dynamics identification](02-rotor-dynamics-identification/README.md) | Identified a first-order transfer function from a 12 V step test. | \(K=18.23\ \mathrm{(rad/s)/V}\), \(\tau=0.173\ \mathrm{s}\). |
| [03 – Pitch dynamics modelling](03-pitch-dynamics-modelling/README.md) | Examined the underdamped free-oscillation response after a 6 V input was removed. | The pitch response was consistent with an underdamped second-order model; the report noted mismatch in decay and steady offset. |
| [04 – Qualitative PID tuning](04-pid-controller-tuning/README.md) | Investigated proportional, derivative and integral gain effects while tracking a square-wave pitch reference. | Proportional action increased response speed; derivative action reduced overshoot; integral action reduced offset but could cause wind-up. |
| [05 – Rotor speed control](05-rotor-speed-control/README.md) | Designed a PI controller using the identified rotor plant model. | Simulated peak time was about 0.52 s; overshoot was about 7.7%, above the 7% target. |
| [06 – Pitch control design](06-pitch-control-design/README.md) | Designed and evaluated PID pitch control in simulation and on hardware. | Simulation: 4.98 s peak time and 0.034% overshoot. Hardware: 5.1 s and 16.7% overshoot, missing both requirements. |

## Engineering workflow

1. Define the system boundary, inputs, outputs and operating configuration.
2. Construct a physical/equation-based representation of the motor and rotor.
3. Implement a simulation block diagram and compare it with measured hardware response.
4. Identify low-order dynamic models from step and free-response tests.
5. Design controllers against transient-response requirements.
6. Evaluate simulation and hardware performance, record deviations and identify likely causes.

## Tools and methods

- MATLAB
- Simulink
- QUARC real-time software
- Quanser Aero-2 hardware
- Block-diagram modelling
- DC motor equivalent-circuit and torque modelling
- First-order transfer-function identification
- Second-order underdamped response analysis
- PI/PID controller tuning
- Step-response and free-oscillation testing
- Simulation-to-hardware validation

## Systems-engineering skills evidenced

- System decomposition and interface understanding
- Mathematical modelling of physical systems
- Parameter identification from experimental response
- Verification against measured data
- Control-system design and tuning
- Requirements-based performance assessment
- Interpretation of model uncertainty and non-ideal hardware behaviour
- Technical reporting and evidence-based conclusions

## Individual contribution statement — complete before publishing

The source report identifies the work as a group project and states that all group members contributed equally to obtaining laboratory results. It allocates report-writing sections as follows:

- Harrison Vessey: methodology, Task 1, Task 4 and half of the conclusion.
- Joseph Pirrie: introduction, literature review, Task 2 and half of the conclusion.
- Tamori Goswami: abstract, Task 3, Task 5 and Task 6.

**My contribution:** [Replace this with your accurate contribution. Identify laboratory activities you personally performed, report sections you authored, analysis you completed, and any independent follow-up work. Do not claim another student's allocated work.]

## Evidence and limitations

The numerical results in the task summaries are transcribed from the group report. The repository currently contains summaries, not the original MATLAB/Simulink models, raw experimental datasets or reproducible code. Add these only if you have permission and can verify their provenance.

The report's key performance findings should be represented accurately:
- The rotor PI simulation reached a peak at approximately 0.52 s but had 7.7% overshoot against a 7% target.
- The pitch PID simulation achieved approximately 4.98 s peak time and 0.034% overshoot against 5 s and 10% limits.
- The pitch hardware result was approximately 5.1 s and 16.7% overshoot, so it did not meet those limits.

## CV use

Suggested portfolio entry:

**Quanser Aero-2 Systems Modelling & Control | MATLAB, Simulink, QUARC**
- Modelled a coupled motor–rotor–pitch system using physical equations and block-diagram representations.
- Identified a first-order rotor transfer function from experimental step-response data and assessed model agreement against hardware.
- Analysed underdamped pitch dynamics and designed PI/PID controllers against peak-time and overshoot requirements.
- Compared simulation and real-time hardware performance, identifying discrepancies associated with friction, noise, saturation and model limitations.

Tailor these bullets to your actual contribution before using them on a CV.

## Source

Based on *The Modelling and Controlling of the Quanser Aero-2*, AERO30021 & AERO30481 Control Engineering (Aerospace) Group Project – Final Report, Group A1_1, dated 11 November 2025. The summaries preserve the reported results and do not add unreported controller gains or model parameters.
