# Introduction to Bayesian Data Analysis 2025

This repository contains the assignments for the "Introduction to Bayesian Data Analysis" course at TUM, completed by Maximilian Fuest (#03746407).

## Repository Structure

```
├── Data/                           # Data files used in assignments
│   ├── heart.csv                   # Heart disease dataset
│   └── shaq.csv                    # Shaquille O'Neal basketball statistics
├── assignments/                    # Assignment files
│   ├── assignment2/                # Assignment 2: Basic Bayesian Analysis
│   │   └── assigment_2_blank.qmd   # Company satisfaction, factory defects, land proportion
│   ├── assignment3/                # Assignment 3: Linear Regression
│   │   └── assigment_3_blank.qmd   # Shaq basketball data analysis
│   ├── assignment4/                # Assignment 4: MCMC and Logistic Regression
│   │   └── assigment_4_blank.qmd   # Binary outcomes, heart disease risk
│   └── assignment5/                # Assignment 5: Multilevel Models
│       └── assignment_5/
│           └── assigment_5_blank.qmd # Multilevel binomial models
└── playground/                     # Additional practice files
```

## Assignments Overview

### Assignment 2: Basic Bayesian Analysis
- **Company Customer Satisfaction**: Analysis of customer reviews with different satisfaction rates
- **Factory Defect Analysis**: Bayesian inference for defect probabilities across factories
- **Earth's Land Proportion**: Estimation using globe tosses and Beta priors

### Assignment 3: Linear Regression with Shaq Data
- **Simple Regression**: Predicting points from field goal attempts
- **Multiple Regression**: Adding free throw attempts as predictor
- **Out-of-Sample Prediction**: Model comparison and error analysis

### Assignment 4: MCMC and Logistic Regression
- **Binary Outcome Modeling**: Bernoulli vs Binomial likelihoods
- **Heart Disease Risk Analysis**: Gender and diabetes effects on coronary heart disease
- **MCMC Implementation**: Metropolis algorithm for normal distribution parameters

### Assignment 5: Multilevel Models
- **Multilevel Binomial Model**: Subject-specific effects in binary choice data
- **Model Comparison**: Complete pooling vs no pooling vs partial pooling
- **Extended Multilevel Model**: Subject and problem-specific effects

## Data Files

- **heart.csv**: Dataset containing information about heart disease risk factors including age, gender, diabetes status, and 10-year coronary heart disease risk
- **shaq.csv**: Basketball statistics for Shaquille O'Neal across multiple seasons including points, field goal attempts, free throw attempts, and other game metrics

## Technical Details

All assignments are written in R using:
- **Quarto** for document generation
- **rethinking** package for Bayesian modeling
- **tidyverse** for data manipulation and visualization
- **rstan** for MCMC sampling

## Author

Maximilian Fuest (#03746407)
TUM - Technical University of Munich
Introduction to Bayesian Data Analysis 2025 