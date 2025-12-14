# Obesity and Hypertension in U.S. Adults (NHANES 2021-2023)

## Table of Contents

* [Overview]
* [Research question]
* [Data Source]
* [Methods]
* [Key Results]

## Overview

This project examines the association obesity and hypertensions among U.S. adults
using data from National and Nutrition Examination Survey (NHANES) 2021-2023.

The analysis focuses on:
* Merging multiple NHANES components
* Constructing clean analytic variables
* Producing descriptive summaries and effect measures (Risk ratio and Odd ratio)
* Presenting results in Quarto report

## Research question

> Are adults with obesity more likely to have hypertension compared to non-obese adults?

## Data Source

* NHANES 2021-2023
* Files used;
  * Demographics (DEMO)
  * Body Measures (BMX)
  * Blood Pressure (BPX)
  
## Methods

#### Data Preparation

* Merged DEMO, BMX, and BPX files using respondent identifier (SEQN)
* Cleaned and recoded demographic variables (age, sex, race/ethnicity)
* Defined obesity as BMI >= 30 kg/m^2
* Calculated mean systolic blood pressure

#### Outcome Definition

* Hypertension: Mean systolic blood pressure >= 140mmHg

#### Analysis

* Generated a descriptive table 1 stratified by obesity status
* Calculated:
  * Risk ratio (RR)
  * Odds ratio (OR)
* Visualized hypertension prevalence by obesity status

## Key Results

* Hypertension prevalence was higher among adults classified as obese compared to
  non-obese adults
* Both risk ratio and odds ratio indicated increased hypertension risk associated
  with obesity

