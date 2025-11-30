# RENEWABLE_ENERGY_FORECASTING
A hybrid renewable-energy forecasting system that integrates cloud-image analysis, air-quality data, and weather parameters to predict real-time solar power output. The solution uses machine-learning models and computer vision to deliver accurate, multi-model solar generation predictions.

Features

*Predicts solar production using structured weather data.
*Uses cloud images to estimate solar-to-load output.
*Combines air-quality and radiation data for improved accuracy.
*Includes a meta-model that compares all models and selects the best predicted output.
*Simple PKL-based deployment workflow.

Model Overview
**Model 1

Files: model1.pkl, model1_general.pkl**
Random Forest model trained on structured solar production dataset.
Uses numerical + categorical features with preprocessing pipeline.
Outputs: General solar production prediction.

**Model 2

File: solar_model.pkl**
Linear Regression trained on brightness, contrast, cloud motion extracted from sky images.
Uses image features to estimate solar-to-load kW output.

**Model 3

File: solar_output_model.pkl**
Random Forest model trained on combined air-quality and weather parameters.
Predicts global radiation (proxy for solar power).

**Model 4

File: model_compare.pkl**
Takes predictions from the three models.
Trains a simple regressor to choose the most reliable combined prediction.
