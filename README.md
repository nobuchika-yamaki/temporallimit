README
Reproducibility code for Results

This repository contains the numerical code used to generate all quantitative results reported in the Results section of the manuscript “Identity Collapse in Delayed Dissipative Systems”.

What this code does

Simulates delayed dissipative systems under discrete-time evolution

Detects identity collapse using the Self-mapping Consistency Index (SMCI)

Computes the critical temporal grain ΔT_c and the normalized ratio ΔT_c / τ

Compares Euler and fourth-order Runge–Kutta (RK4) integration schemes

Outputs all results as a CSV file (no figures are generated)

Output

Running the script produces:

results_reproducibility.csv


which contains:

γ (dissipation rate)

τ (delay time)

α (nonlinearity)

random seed

ΔT_c detected with Euler

ΔT_c / τ (Euler)

ΔT_c detected with RK4

ΔT_c / τ (RK4)

Censored cases (no identity collapse within the explored range) are recorded as None.

Requirements

Python ≥ 3.9

NumPy

No other dependencies are required.

How to run
python results_reproducibility.py


Execution time depends on hardware and parameter range.

Relation to the manuscript

All numerical values reported in Section 3 (Results), including scaling relations, censoring rates, and solver-independence, were obtained directly from the output of this code.

Figures shown in the manuscript were generated separately from the CSV and are not included here, to ensure strict separation between numerical analysis and visualization.
