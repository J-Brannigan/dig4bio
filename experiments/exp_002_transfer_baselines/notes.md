## Hypothesis
"Our best performing model so far has just been by taking the average analyte concentrations across the source devices, and I think that performing even simple calibration will beat this."

## Actual Results

prediction_model: LinearRegression(), calibration_model: None, calibrate: False, train_on_target: True -> -0.61001
prediction_model: AveragePredictor(), calibration_model: LinearRegression(), calibrate: True, train_on_target: False -> -0.61001
prediction_model: AveragePredictor(), calibration_model: None, calibrate: False, train_on_target: False -> -0.00913 (Previous best)
prediction_model: XGBRegressor(), calibration_model: XGBRegressor(), calibrate: True, train_on_target: False -> 0.18194 (New best)

## Findings
- A linear regressor cannot be used as both the predictor model type and the calibration model type on the same data
- Analyte averages cannot be used as a predictor model type and then linear regressor used as the calibration model type on the same data.
- When linear regression is used as the predictor, the performance was very bad unless trained on the target device
- Best model performance (local CV) so far was XGBoost as prediction and calibration model type and also trained on source data in each fold
- When submitted to kaggle, XGBoost scored worse than our previous best (linear regression trained on transfer plate).

## Discussion

Locally it looks like linear regression and/or the average regressor was too simple to perform well, and models such as XGBoost are required.

However, once we tried uploading to kaggle, the performance of the XGBoost model was actually worse than just a linear regressor trained on the transfer plate (+0.05144 LR vs -0.32247 XGB). This mismatch between local CV and kaggle is concerning. We will need to dig into local CV values a bit more. Perhaps we can start plotting the range of device-level r^2 scores rather than just averaging them. Then we get to see what the 'worst-case' might look like if the transfer plate behaves as bad as our worst performing held-out device locally.

On another note, this has all been on raw data, so it's good to see that we can get positive r^2 average without doing any spectral preprocessing 

## Conclusion
Calibration by training a second model to predict residuals does improve model performance slightly. Average local CV R^2 shouldn't be trusted blindly - more local digging into values required.

## Ideas
- Try out further models families further such as xgboost, Support Vector Machines, Neural Networks, K-Nearest Neighbours etc.
- Try plotting variance of local CV values for common training/calibration configurations
- Try simple spectral preprocessing steps.

## Mathematical Proofs

### Linear Method Proof 1

Applying linear regression as the prediction model and also linear regression as the calibration model on the same data is pointless. The calibration model's parameters all go to 0 as two linear regressors in series are equivalent to one linear regressor. Suppose the original model is:

$$
\hat{y}_1 = X\beta_1 + c_1
$$

The residuals are:

$$
r = y - X\beta_1
$$

We then train a second linear regression model:

$$
\hat{r} = X\beta_2 + c_2
$$

The combined prediction is:

$$
\begin{aligned}
\hat{y}_{\text{final}} &= \hat{y}_1 + \hat{r} \\
\hat{y}_{\text{final}} &= X\beta_1 + X\beta_2 \\
&= X(\beta_1 + \beta_2) + C
\end{aligned}
$$

This is mathematically equivalent to a single linear regression model.

### Linear Method Proof 2

Applying analyte averages as the prediction model and also linear regression as the calibration model on the same data is pointless. The calibration model acts to produce equivalent predictions as one linear regressor for the combined model. Suppose the original model is:

$$
\hat{y}_1 = \bar{y}
$$

The residuals are:

$$
r = y - \bar{y}
$$

We then train a linear regression model:

$$
\hat{r} = X\beta_1 + c
$$

The combined prediction is:

$$
\begin{aligned}
\hat{y}_{\text{final}} &= \hat{y}_1 + \hat{r} \\
&= \bar{y} + X\beta_1 \\
&= X\beta_1 + (c + \bar{y})\\
&= X\beta_1 + C
\end{aligned}
$$

As the average analyte concentrations get absorbed into the constants, this is mathematically equivalent to a single linear regression model.