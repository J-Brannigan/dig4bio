## Question
Does calibration improve the performance of the model at all?

## Description

This Experiment aims to determine whether calibration on the measuring device helps with predictive capability.

## Ideas

Our best performing model so far has just been by taking the average analyte concentrations across the source devices. This seems a good base to
go from. Assuming the source devices average and then calibrating a model to predict deviations from that average based on measurements from the 
target device would probably yield the highest performance. However, we should probably try a few options.

### Linear Regression
- For each fold_idx value X:
  - Train linear regressor (model "A") on all source devices data where fold_idx != X.
  - Use model A to predict target device data where fold_idx != X
  - Train a second calibration model (linear regressor, model "B") to predict the residuals between trained model predictions and target device data where fold_idx != X
  - Combine both models into one regressor object (model "AB")
  - Test combined model AB on target device data where fold_idx = X

## Average Base
- For each fold_idx value X:
  - Calcualte analyte averages over all source devices data where fold_idx != X.
  - Train a calibration model (linear regressor, model "A") to predict the residuals between source device analyte averages and target device data where fold_idx != X
  - Combine average baseline and linear regressor calibration into one regressor object "B" 
  - Test combined model B on target device data where fold_idx = X

## Hypothesis
Our best performing model so far has just been by taking the average analyte concentrations across the source devices, and I think that
performing even simple calibration will beat this.