# CS430 Final Project — Predicting Hourly Bike-Sharing Demand

**Author:** Tudor Iordan
**Course:** CS-430-01 — Machine Learning
**University:** Bellarmine University
**Semester:** Fall 2026

## Project Overview

This project investigates the effectiveness of machine learning for predicting hourly bicycle rental demand using temporal, seasonal, and weather-related information.

## Research Question

How accurately can machine learning models predict hourly bike-sharing demand in Washington, D.C., using weather conditions, seasonal factors, and temporal characteristics, and which factors are most useful for predicting demand?

## Dataset

The Bike Sharing dataset was obtained from the UCI Machine Learning Repository and contains 17,379 hourly observations from the Capital Bikeshare system during 2011 and 2012.

- Training set: 8,645 observations from 2011.
- Testing set: 8,734 observations from 2012.
- Input features: 10.
- Target variable: Total hourly bicycle rentals (`cnt`).

Dataset source: [https://archive.ics.uci.edu/dataset/275/bike+sharing+dataset](https://archive.ics.uci.edu/dataset/275/bike+sharing+dataset)

License: Creative Commons Attribution 4.0 International (CC BY 4.0).

## Machine Learning Models

The following models were implemented and compared:

- Dummy Regressor (baseline)
- Linear Regression
- Random Forest Regression
- Gradient Boosting Regression
- Tuned Random Forest Regression

Five-fold TimeSeriesSplit cross-validation and GridSearchCV were used for model evaluation and hyperparameter optimization.

## Results

| Model               | CV RMSE | Test MAE | Test RMSE | Test R² |
| ------------------- | ------: | -------: | --------: | ------: |
| Dummy Regressor     | 146.266 |  168.252 |   227.808 |  -0.189 |
| Linear Regression   |  88.502 |  110.178 |   158.026 |   0.428 |
| Random Forest       |  74.183 |   91.049 |   127.849 |   0.625 |
| Gradient Boosting   |  78.684 |  102.571 |   149.968 |   0.485 |
| Tuned Random Forest |  74.180 |   91.286 |   128.143 |   0.624 |

The Tuned Random Forest containing 50 decision trees was selected as the final model based on cross-validation performance and computational efficiency.

## Key Findings

- The selected model reduced testing RMSE by 43.75% compared to the baseline.
- Hour of the day, temperature, and working day status were the three most important predictors.
- Average hourly bicycle rental demand increased by 63.2% between 2011 and 2012.
- The selected model underestimated demand in 81.01% of testing observations.
- The largest average absolute prediction errors occurred during peak commuting hours.

## Technologies Used

- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

## How to Run the Notebook

1. Download the notebook and the `bike_sharing_hour.csv` dataset.
2. Upload both files to Google Drive.
3. Open the notebook using Google Colab.
4. Connect Google Drive when prompted.
5. Update the dataset file path to match its location in your Google Drive.
6. Select Runtime → Run all to execute the entire notebook.

## Repository Contents

- `CS_430_Final_Project.ipynb` — Machine learning implementation and experimental results.
- `CS430_Final_Project_Report.`pdf — Written research report.
- `bike_sharing_hour.csv` — Original dataset.
- `bike_sharing_Readme.txt` — Dataset documentation.
- `CS430_Final_Project_Presentation.pptx` — Final presentation.
- `requirements.txt` — Python dependencies.

## AI-Use Statement
ChatGPT was used as a supporting tool, primarily to assist with Python code development, debugging, and improving the wording and clarity of the written report.

I executed the notebook in Google Colab, reviewed and verified the experimental results, and take responsibility for the final methodological decisions, interpretation of the findings, and conclusions presented in this project.

## References

Fanaee-T, H., & Gama, J. (2013). Bike Sharing Dataset. UCI Machine Learning Repository.

Fanaee-T, H., & Gama, J. (2013). Event labeling combining ensemble detectors and background knowledge. Progress in Artificial Intelligence. [https://doi.org/10.1007/s13748-013-0040-3](https://doi.org/10.1007/s13748-013-0040-3)
