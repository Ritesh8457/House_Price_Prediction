# House_Price_Prediction

Model Comparison Report
Objective
The objective of this project is to compare regression models for house price prediction and select the most reliable model for production use.

Models Used
The following models were trained and evaluated on the Ames Housing dataset:

Ridge Regression
Random Forest Regressor
Gradient Boosting Regressor
HistGradientBoostingRegressor
Blended Ensemble (weighted average of the four models)
Evaluation Metrics
The models were evaluated using the following performance metrics:

R² Score
Mean Absolute Error (MAE)
Root Mean Squared Error (RMSE)
Mean Absolute Percentage Error (MAPE)
MAE and MAPE are reported on back-transformed price values so they reflect dollar-space prediction quality.

Model Performance Comparison
Model	Performance Summary
Ridge Regression	Stable linear baseline with consistent generalization
Random Forest Regressor	Strong ensemble baseline with robust predictions
Gradient Boosting Regressor	High predictive power and non-linear modeling strength
HistGradientBoostingRegressor	Fast gradient boosting with strong structured-data performance
Blended Ensemble	Best overall accuracy and most stable predictions across folds
Best Model for Production
Based on the evaluation results, the Blended Ensemble is recommended for production deployment because:

It achieved the lowest RMSE and highest R² among the tested models
It produced the lowest MAE in dollar terms
It combines complementary strengths of multiple models
It reduces variance and improves stability on unseen data
It is more robust than any single model in the comparison
Conclusion
Ensemble modeling provided the best balance of accuracy and reliability for house price prediction. The blended ensemble is the top recommendation for deployment, with the single best tree-based model as a strong fallback option.
