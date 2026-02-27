# State-Dependent Behavioural Deposit Beta Simulation

## Overview
This project simulates deposit behaviour under stochastic interest rate paths
using a state-dependent behavioural beta model.

The model demonstrates how deposit pass-through increases during tightening regimes,
introducing nonlinearity into balance sheet projections.

## Model Structure

Deposit Dynamics:
D_t = D_{t-1} + beta_t * Δr_t + ε_t

State-Dependent Beta:
beta_t = beta_0 + gamma * Stress_t

Stress is defined as positive rate shocks.

## Key Insight
Static beta assumptions underestimate behavioural convexity.
Monte Carlo simulations reveal nonlinear deposit responses during stress regimes.

## Tools Used
- Python
- NumPy
- Statsmodels
- Matplotlib

## Author
Jiaqi Zhang