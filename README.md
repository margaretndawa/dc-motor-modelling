# DC motor parameter estimation and simulation

Academic robotics and mechatronics project exploring the electrical and mechanical dynamics of a DC motor using measured voltage/current data and numerical simulation.

## Implementation

- Estimate electrical resistance by fitting voltage against current through the origin.
- Calculate motor parameters from supplied measurements and constants.
- Solve a simplified coupled motor model using MATLAB's `ode45`.
- Generate plots of current, angular velocity and angular position at multiple input voltages.
- Construct a corresponding Simulink block model programmatically.

## Repository contents

- `U_I.csv`: measurement data.
- `Lab2_main.m`: parameter calculations, numerical simulation and plot export.
- `Lab2_simulink.m`: Simulink model-building function.
- `Lab2_run_simulink.m`: simulation and plotting script.

## Reproduction

Open the repository folder in MATLAB and run `Lab2_main`. The script reads the CSV and is designed to export plots and a parameter table into `lab2_graphs/`.

The Simulink portion requires MATLAB and Simulink. The model-builder function is named `build_lab2_simulink` but is stored in `Lab2_simulink.m`; the filename needs to match the function name before the runner can invoke it normally. Run the model builder only in a working copy, as it replaces any existing `lab2_motor_model.slx` file.

## Status and limitations

Coursework using a simplified motor model without an explicit load or friction term. Simulation outputs have not been independently rerun or validated as part of this documentation update.
