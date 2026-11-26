# Task 01 — System Block-Diagram Modelling

## Objective
Develop a block-diagram representation of the Quanser Aero-2 thruster in its one-degree-of-freedom pitch configuration, then compare simulated rotor-speed behaviour with measurements from the physical platform.

## System description
The tested actuator path maps motor input voltage to rotor angular speed. The report represents the motor electrically and mechanically:
- The electrical model applies Kirchhoff's voltage law to motor voltage, winding resistance, inductance, current and back EMF.
- Under the stated approximation \(L_m \ll R_m\), motor current is expressed in terms of applied voltage and motor speed.
- The mechanical model relates equivalent shaft inertia to motor torque and drag torque.
- Motor torque is proportional to armature current; drag torque is proportional to rotor speed.

The resulting relationships were implemented as a thruster simulation block. A separate hardware-in-the-loop path applied the same input to the Aero-2 and measured rotor speed, enabling a direct comparison.

## Test approach
A square-wave voltage signal with a 5 V offset was used. The report describes tests with constant input levels of 5 V, 10 V and 15 V. The simulated thruster and physical hardware were driven in parallel, and their rotor-speed responses were compared.

## Results and interpretation
The simulated and measured responses followed broadly similar trends, but differences were visible:
- During the first two tests, measured rotor speed was higher than the simulation during the input-on interval.
- The report suggests motor heating as a possible explanation: winding resistance may have been lower before the motor warmed, increasing speed; later heating may have increased resistance.
- During the input-off interval, the physical rotor response was slower than the simulation.
- The report also identifies steady-state error during the off-state response and attributes it to differences in proportional/integral gain behaviour between hardware and simulation.

The block diagram was justified against the motor/load schematic and governing equations, while the measured-versus-simulated plots provided an experimental check of the model.

## Engineering significance
This task demonstrates system decomposition, translation of physical laws into a simulation structure, hardware-in-the-loop comparison and interpretation of model mismatch. It also highlights the importance of considering temperature-dependent parameters and controller/model differences.

## Tools and methods
- MATLAB / Simulink
- QUARC hardware-in-the-loop interface
- DC motor electrical and mechanical modelling
- Block-diagram simulation
- Square-wave input testing
- Measured-versus-simulated response comparison

## Evidence to add
If available and approved for publication, add:
- The overall Simulink block diagram.
- The thruster subsystem diagram.
- Input voltage and rotor-speed plots for 5 V, 10 V and 15 V tests.

## Source
Group report, Task 1: System Block Diagram Modelling, printed pages 10–12 (PDF pages 11–13).
