# LRSPR-Biosensor-Optimization
Surrogate-Driven NSGA-II Optimization of ReS2/LiNbO3 Enhanced LRSPR Biosensor

# Surrogate-Driven NSGA-II Optimization of LRSPR Biosensor

**Machine Learning | Computational Nanophotonics | Multi-Objective Optimization**

## Project Overview

This project presents a machine-learning-driven inverse design and multi-objective optimization framework for a ReS2/LiNbO3-enhanced Long-Range Surface Plasmon Resonance (LRSPR) biosensor.

The proposed biosensor consists of a 2S2G / Cytop / Metal (Ag, Al, Au) / LiNbO3 / ReS2 multilayer structure operating at a wavelength of 633 nm.

## Objectives

- Develop accurate surrogate models for optical performance prediction.
- Benchmark ANN and KAN models.
- Perform multi-objective optimization using NSGA-II.
- Optimize imaging sensitivity, FWHM, and penetration depth.
- Evaluate fabrication tolerances and measurement resolution.
- Analyze design stability and repeatability.

## Repository Structure

```text
LRSPR-Biosensor-Optimization/
│
├── README.md
│
├── docs/
│   └── LRSPR_Biosensor_Optimization_Project_Summary.pdf
│
├── notebooks/
│   ├── LRSPR_1_Data_Generation_v5.ipynb
│   ├── LRSPR_2_Surrogate_NSGA2_v5.ipynb
│   └── LRSPR_3_Sweep_and_Sensitivity_v5.ipynb
│
├── figures/
│   ├── Fig01.png
│   ├── Fig02.png
│   ├── Fig03.png
│   ├── Fig04.png
│   ├── Fig05.png
│   ├── Fig06.png
│   ├── Fig07.png
│   ├── Fig08.png
│   ├── Fig09.png
│   ├── Fig10.png
│   ├── Fig11.png
│   ├── Fig12.png
│   └── Fig13.png
│
├── data/
│   └── README.md
│
└── src/
    └── README.md
```

## Methodology

### 1. Surrogate Modeling
- Multi-output regression
- ANN and KAN benchmarking
- Grouped 5-fold cross-validation
- Extrapolation testing
- Validity classification

### 2. NSGA-II Optimization
- Multi-objective optimization
- Pareto front analysis
- Robust optimization
- Fabrication tolerance analysis
- Exact TMM verification

### 3. Sensitivity Analysis
- Angular resolution sweep
- Rmin constraint sensitivity
- Repeatability analysis
- Monte Carlo tolerance testing

## Key Results

- ANN-large achieved mean cross-validated R2 of 0.99986.
- ANN demonstrated strong extrapolation performance.
- Surrogate-assisted optimization reduced exact TMM evaluations by 16x to 48x.
- Optimized Al configuration achieved maximum FOM of 438.3 RIU^-1.
- Balanced Ag design achieved 100% pass rate across 300 Monte Carlo tolerance perturbations.

## Technologies Used

- Python
- PyTorch
- NumPy
- Pandas
- Scikit-learn
- Matplotlib
- Jupyter Notebook
- NSGA-II
- Transfer Matrix Method (TMM)

## Execution Order

Run notebooks in the following order:

1. LRSPR_1_Data_Generation_v5.ipynb
2. LRSPR_2_Surrogate_NSGA2_v5.ipynb
3. LRSPR_3_Sweep_and_Sensitivity_v5.ipynb

Note: Required datasets, dependencies, and paths must be configured before running subsequent notebooks.

## Documentation

Refer to the `docs/` directory for the complete project summary.

## Author

**Shrashti**

## License

Not specified.
