# Roadmap

## Contents

- [1. Clean Datasets ✅](#1-clean-datasets)
  - [1.1 Clean 8-device datasets ✅](#11-clean-8-device-datasets-)
  - [1.2 Clean transfer plate dataset ✅](#12-clean-transfer-plate-dataset-)
  - [1.3 Clean 96-sample dataset ✅](#13-clean-96-sample-dataset-)
- [2. Standardise Wavenumber Grids ✅](#2-standardise-wavenumber-grids-)
- [3. Implement CV Strategy ✅](#3-implement-cv-strategy-)
- [4. Perform Baseline Experiments ✅](#4-perform-baseline-experiments-)
- [5. Perform Calibration Baseline Experiments ✅](#5-perform-calibration-baseline-experiments-)
- [6. Investigate standard spectral preprocessing methods 🚧](#6-investigate-standard-spectral-preprocessing-methods-)

## Current Priority ✅

General experiments

## Project Gates
- Clean datasets ✅
- Choose shared wavenumber grid strategy ✅
- Transform all spectra to shared grid ✅
- Combine 8-device training data ✅
- Implement CV strategy ✅
- Run baseline experiments ✅
- Run calibration / transfer experiments ✅
- Investigate standard spectral preprocessing methods 🚧

# 1. Clean Datasets
This is just basic cleanup - ensuring no nulls, standarising columns shapes, removal of erroenous characters
## 1.1 Clean 8-device datasets ✅

### Status:
Completed

### **Description:**
Standardise the eight source datasets so they share a consistent structure and can be processed together.

### **Tasks:**
- Check for missing or invalid values.
- Clean column names.
- Separate spectral measurements from concentration labels.
- Record each device's wavenumber grid.

### **Output:**
- One cleaned csv file per source device. ✅
- A reusable transformation function. ✅
- A reusable CLI command. ✅
- A short summary of each device's shape, target columns, sample count and wavenumber range. ✅

## 1.2 Clean transfer plate dataset ✅

### Status:
Complete

### **Description:**
Clean transfer plate dataset ready for shared-grid transformation.

Notes:
- Removed square brackets from spectral columns.
- Labelled spectral columns with wavenumbers.
- Stripped whitespace from sample names.
- Forward-filled sample names due to repeated measurements.

### **Output:**
- One cleaned csv file for the transfer plate. ✅
- A reusable transformation function. ✅
- A reusable CLI command. ✅
- A short summary of the data shape, target columns, sample count and wavenumber range. ✅

## 1.3 Clean 96-sample dataset ✅

### Status:
Complete

### **Description:**
Clean 96-sample dataset ready for shared-grid transformation.

Notes:
- Removed square brackets from spectral columns.
- Labelled spectral columns with wavenumbers.
- Stripped whitespace from sample names.
- Forward-filled sample names due to repeated measurements.

### **Output:**
- One cleaned csv file for the 96-sample plate. ✅
- A reusable transformation function. ✅
- A reusable CLI command. ✅
- A short summary of the data shape, target columns, sample count and wavenumber range. ✅

# 2. Standardise Wavenumber Grids ✅
### Status:
Complete

### **Description:**
Raman spectra from different devices may use different wavenumber grids. To train models across devices and predict consistently, all spectra need to be represented on a common grid.

### **Goal:**
Define and implement the shared wavenumber grid strategy

Options:
- Use a fixed manually chosen grid over the common wavenumber range.
- Use the intersection of all device grids.
- Define the grid from training data only inside each CV fold.
- Use one global grid based only on x-axis positions, not labels or intensities.

Notes:
- A single shared wavenumber strategy has been implemented - pick a start and end wavenumber and a wavenumber step size, and generate a grid. Then interpolate each spectra onto that grid.
- Most of the time a grid over the fingerprint region (300-1800)cm^-1 with single cm^-1 steps and linear b-spline interpolation will be used, but yaml config files can be used to change this approach easily.

### **Output:**
- Documented chosen grid strategy ✅
- A reusable transformation function. ✅
- All cleaned datasets transformed to the same spectral columns.✅

# 3. Implement CV Strategy ✅
### Status:
Complete

### **Description:**
To ensure the performances we measure are accurate to the true performance, we need to implement a cross validation strategy. This will require us to train and test the model multiple times and then consider the spread and average.

### **Goal:**
- Define and implement a reusable cross validation strategy

Notes:
- Although we will likely just be using the main cross validation across the shared grid source dataset, we will also need to write a function for cross validation across one dataset ready for attempting to measure performance on just the transfer plate.

### **Output:**
- Documented cross validation strategy/strategies ✅
- A resusable cross validation function/functions ✅

# 4. Perform Baseline Experiments ✅
### Status:
Status: Completed

### **Description:**
We should get an idea of how various simple models and approaches work on the data we have before we try to implement more complex techniques. This gives us a baseline performance to beat.

### **Goal:**
Produce rough baseline performance goal(s) for more advanced models to beat

### **Options:**
We should try out
- Use **linear regression**. Use only the shared-grid source dataset. For each device, hold that device out as the target device. For each fold_idx value, test on that fold of the target device and train on all other **folds** excluding that same fold_idx value.
- Use **analyte averages**. Use only the shared-grid source dataset. For each device, hold that device out as the target device. For each fold_idx value, test on that fold of the target device and train on all other **folds** excluding that same fold_idx value.
- Use **linear regression**. Use only the shared-grid source dataset. For each device, hold that device out as the target device. For each fold_idx value, test on that fold of the target device and train on all other **devices** excluding that same fold_idx value.
- Use **analyte averages**. Use only the shared-grid source dataset. For each device, hold that device out as the target device. For each fold_idx value, test on that fold of the target device and train on all other **devices** excluding that same fold_idx value.

So basically:

| Name | Method | Train Data | Test Data |
|---|---|---|---|
| Linear Target| Linear Regression | (Target device) NOT fold_idx | (Target device): fold_idx |
| Averages Target | Analyte Averages | (Target device): NOT fold_idx | (Target device): fold_idx |
| Linear Sources | Linear Regression | (NOT Target Device): NOT fold_idx | (Target Device): fold_idx |
| Averages Sources | Analyte Averages | (NOT Target Device): NOT fold_idx | (Target Device): fold_idx |

## 5. Perform Calibration Baseline Experiments ✅
### Status:
Status: Completed

### **Description:**
We should get an idea about how well basic calibration training procedures works. We should hopefully see a slight increase from the basic baseline experiments performed in the previous stage.

### **Goal:**
Produce rough baseline calibration model performance goal(s) for more advanced models to beat

### **Options:**
Use only the shared-grid source dataset. For each device, hold that device out as the target device and label all the others as 'sources'.

Then
- For each fold_idx value X:
  - Train on all sources data where fold_idx != X. Use linear regression.
  - **METHOD HERE**
  - Test on target device data where fold_idx = X

Method:
  - Use trained model to predict target device data where fold_idx != x
  - Train a second calibration model to predict the residuals between trained model predictions and target device data where fold_idx != X. Use linear regression.
  - Combine both models into one regressor object

## 6. Investigate standard spectral preprocessing methods 🚧
### Status:
Status: In Progress

### **Description:**
We should implement and investigate the usage of common preprocessing methods to determine which perform well against our data.

### **Goal:**
Produce reusable functions to preprocess the spectral data and determine a list of methods which perform well.

### **Options:**
1) **Spike removal**
    - Modified-Z-Score
2) **Baseline correction**
      - Polynomial correction
      - Rubberband correction
      - Asymmetric Least Squares, ALS
      - airPLS / arPLS / improved ALS variants
      - SNIP
3) **Smoothing**
      - Savitzky-Golay
      - Moving Average 
4) **Normalisation**
    - Area/total intensity normalisation
    - Standard Normal Variate, SNV
5) **Mean Centering**
6) **Direct Standardisation**

### **Output:**
- At least one resusable function for each preprocessing method ✅