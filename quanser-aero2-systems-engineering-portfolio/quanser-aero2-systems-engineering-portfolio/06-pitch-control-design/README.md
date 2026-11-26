# Task 06 — Pitch Control Design

## Objective
Design and evaluate a PID controller for Aero-2 pitch-angle control, comparing simulated and hardware responses against peak-time and percentage-overshoot requirements.

## Design requirements
- Peak time: 5 s
- Maximum percentage overshoot: 10%

The PID gains were calculated using parameters identified for the Aero-2 plant. The report states that the simulated motor voltage remained within drive limits.

## Simulation results
The simulated pitch response achieved:
- Peak time: approximately 4.98 s
- Percentage overshoot: approximately 0.034%

The simulation therefore met both stated design requirements.

## Hardware results
The physical response differed from simulation:
- Peak time: approximately 5.1 s
- Percentage overshoot: approximately 16.7%
- The pitch angle approached the reference more slowly and then relaxed towards steady state.
- The voltage trace showed high-frequency activity, interpreted in the report as controller action against disturbances and friction.

The hardware result did not meet either the 5 s peak-time requirement or the 10% overshoot limit.

## Engineering interpretation
The difference between simulation and hardware illustrates the limits of a simplified plant model. The report identifies friction, sensor noise and minor modelling error as expected contributors to real-world deviation. The high-frequency voltage activity also indicates that the physical controller was responding to non-ideal behaviour not represented fully by the simulation.

This task is particularly relevant to systems engineering because it links a defined performance specification to simulation evidence, hardware test results and an explicit pass/fail assessment.

## Tools and methods
- PID controller design
- Plant-parameter-based gain calculation
- Pitch reference tracking
- Motor voltage monitoring
- Peak-time and overshoot measurement
- Simulation-versus-hardware verification

## Evidence to add
Add the three source plots if available: rotor speed versus time, voltage versus time, and pitch angle versus time. Preserve clear labels distinguishing simulation from hardware.

## Source
Group report, Procedure 6: Pitch Control Design, printed page 18 (PDF page 19).
