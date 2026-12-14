
# SensorLab — Air Quality Analysis

An interactive web-based prototype for the statistical analysis of sensor accuracy and measurement errors using real-world air-quality data.


## Live Demo

[Launch SensorLab](https://sensorlab-six.vercel.app/)

The interactive website is deployed on Vercel and
can be accessed directly through a web browser.
No installation is required.


## Academic Project Details

- Institution: Techno Main Salt Lake
- Department: CSE (AIML)
- Subject: Probability and Statistics
- Subject Code: PCC-AIML 501
- Semester: V
- Academic Session: 2026–27
- Project Supervisor: Dr. Anushree Pandey

## Project Overview

SensorLab investigates the accuracy, precision and measurement errors of low-cost air-quality sensors using statistical analysis and machine learning.

The project uses the UCI Air Quality dataset and analyses three pollutants:

- Carbon Monoxide (CO)
- Nitrogen Oxides (NOx)
- Nitrogen Dioxide (NO2)

The original dataset contains 9,357 hourly observations, of which 8,991 records remain after data cleaning.

## Website Features

- Interactive research dashboard
- Historical sensor data exploration
- Date-based data filtering
- Interactive graphs and visualizations
- Descriptive statistical analysis
- Hypothesis testing and confidence intervals
- Measurement error analysis
- Custom-input concentration prediction
- Comparison of calibration models
- Sensor drift and outlier analysis
- Environmental condition analysis
- CSV data export
- Original experimental results

## Calibration Models

The website supports concentration prediction using:

1. Simple Linear Regression
2. Multiple Linear Regression
3. Random Forest Regression

Users can enter new sensor readings and environmental conditions to generate predictions.

The Compare All Models option allows simultaneous comparison of predictions from all three models.

## Statistical Techniques

- Mean and measurement bias
- Variance and standard deviation
- Mean Absolute Error (MAE)
- Root Mean Square Error (RMSE)
- Pearson correlation coefficient
- One-sample t-test
- F-test
- Levene's test
- Shapiro-Wilk normality test
- Confidence intervals
- Statistical power analysis
- Z-score-based outlier detection

## Technologies Used

### Frontend

- HTML5
- CSS3
- JavaScript

### Statistical Analysis and Machine Learning

- Python
- NumPy
- pandas
- SciPy
- Matplotlib
- Scikit-learn

### Development and Deployment

- Visual Studio Code
- Live Server
- GitHub
- Vercel

## Project Structure

    SensorLab/
    ├── index.html
    ├── styles.css
    ├── app.js
    ├── data.js
    ├── forest.js
    ├── README.md
    ├── .nojekyll
    └── research/
        └── Air_Quality_Project_Source_Code.ipynb


## Research Implementation

The research folder contains the original Python
notebook used for data cleaning, statistical analysis,
calibration, machine learning and experimental
visualization.

The website uses the processed research data,
trained regression coefficients and exported
Random Forest decision trees to perform
predictions directly in the browser.

## Dataset Source

UCI Machine Learning Repository — Air Quality Dataset

Official Dataset:
https://archive.ics.uci.edu/dataset/360/air+quality

DOI:
https://doi.org/10.24432/C59K5F

## Limitations

- The website uses historical air-quality data.
- It is not a live air-quality monitoring system.
- Prediction accuracy depends on the selected model
  and the supplied sensor readings.
- Predictions outside the training data range
  may be unreliable.
- The prototype is intended for academic and
  educational purposes.

## Conclusion

SensorLab demonstrates the practical application
of probability, statistics and machine learning
in evaluating sensor performance, understanding
measurement errors and improving sensor calibration.


## Project Resources

- [Complete Project Report (PDF)](docs/Probability_and_Statistics_Project_Report_CSE_AIML_Sec_C.pdf)
- [Original Python Source Code](research/Air_Quality_Project_Source_Code.ipynb)
- [UCI Air Quality Dataset](https://archive.ics.uci.edu/dataset/360/air+quality)
