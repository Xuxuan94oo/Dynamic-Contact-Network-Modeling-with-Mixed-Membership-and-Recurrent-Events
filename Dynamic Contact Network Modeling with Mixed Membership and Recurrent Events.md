# **Dynamic Contact Network Modeling with Mixed Membership and Recurrent Events**

## **Overview**

This repository contains MATLAB code for a semiparametric modeling framework for dynamic contact networks, integrating the mixed membership stochastic blockmodel (MMSB) with recurrent event processes.

The proposed framework simultaneously characterizes overlapping community structures and continuous-time interaction dynamics within an additive risk formulation. A variational expectation–maximization (VEM) algorithm is developed for parameter estimation and latent community inference.

The repository is intended to facilitate the reproducibility of the numerical experiments and methodological implementation presented in the associated manuscript.

## **Methodological Framework**

The proposed model incorporates the following components:

- Mixed membership representation of latent community structures.
- Continuous-time modeling of recurrent contact events.
- Community-pair-specific baseline intensity functions.
- Covariate effects within an additive risk framework.
- Variational inference for latent community memberships.
- Joint estimation of baseline intensity functions and regression coefficients.
- Positivity constraints on the estimated intensity functions.

For a directed network consisting of (n) nodes and (Q) latent communities, the individual membership vector follows a Dirichlet distribution:
$$
 \boldsymbol{\pi}_i \sim
 \operatorname{Dirichlet}(\boldsymbol{\alpha}).
$$
Conditional on the latent community assignments, the contact intensity between nodes (i) and (j) is specified as
$$
h_{ij}^{(q,l)}(t)=

h_0^{(q,l)}(t)
 +
 \boldsymbol{X}_{ij}^{\top}\boldsymbol{\beta}_{ql}
$$
Here, $(h_0^{(q,l)}(t))$ denotes the community-pair-specific baseline intensity function, and $ (\boldsymbol{\beta}_{ql})$ represents the corresponding regression coefficients.

## **Estimation Algorithm**

Parameter estimation is performed using a variational expectation–maximization algorithm.

The main computational procedures include:

1. Initialization of model parameters and variational parameters.
2. Updating the variational distributions of latent community assignments.
3. Updating individual mixed membership parameters.
4. Joint estimation of baseline intensity functions and regression coefficients under positivity constraints.
5. Updating the Dirichlet hyperparameters.
6. Evaluating the evidence lower bound (ELBO) and checking convergence.

Multiple initializations can be used to mitigate sensitivity to initialization, with the final solution selected according to the attained ELBO.

## **Simulation Studies**

The simulation framework is designed to investigate the performance of the proposed method under different network sizes, numbers of latent communities, degrees of membership overlap, and baseline interaction intensities.

The main simulation settings considered in the associated study include:

| **Parameter** | **Description**                      | **Values**   |
| ------------- | ------------------------------------ | ------------ |
| `N`           | Number of nodes                      | 50, 100, 200 |
| `Q`           | Number of latent communities         | 2, 3, 4      |
| `T`           | Observation period                   | 1            |
| `alpha0`      | Dirichlet concentration parameter    | 0.05, 0.10   |
| `omega`       | Baseline intensity scaling parameter | 10, 20       |

The simulation framework allows these parameters to be modified to investigate additional scenarios.

### **Performance Evaluation**

The estimation performance can be assessed using the following measures:

- Adjusted Rand Index (ARI)
- Relative Error (RE)
- Root Mean Squared Error of membership estimates (RMSE)
- Mean Absolute Error of membership estimates (MAE)
- Jensen–Shannon Divergence (JSD)
- Integrated Squared Error (ISE)
- Computational time

## **Main MATLAB Script**

```
bctest_sample_new.m
```

This script provides an illustrative implementation of the simulation and estimation procedure, including:

- Generation of individual mixed membership vectors.
- Generation of latent community assignments.
- Generation of recurrent contact events.
- Construction of node-pair covariates.
- Variational parameter estimation.
- Estimation of baseline intensity functions and regression coefficients.
- Evaluation of estimation accuracy.

## **Software Requirements**

The implementation is written in MATLAB.

The following MATLAB toolboxes may be required:

- Statistics and Machine Learning Toolbox
- Optimization Toolbox

All required auxiliary MATLAB functions should be placed in the working directory or added to the MATLAB search path.

## **Getting Started**

Clone or download the repository and open MATLAB.

Navigate to the repository directory and run:

```matlab
addpath(genpath(pwd));

bctest_sample_new
```

The simulation parameters can be modified directly in the main script.





