# Music-recommendation-IOT

IoT-Driven Context-Aware Music Recommendation

An end-to-end machine learning system that detects a user's physical activity from wearable sensor data and recommends Spotify songs that match it in real time. Built in Apache Spark on Databricks as a 4-person team course project (Spring 2026).

The problem

Music platforms recommend songs based on listening history, so a user gets the same suggestions whether they're running, walking, or resting. This project adds real-time context: heart rate and motion data decide the energy of the music.

What we built
Data pipeline (PySpark on Databricks): cleaned, standardized, and structured 2.8M+ wearable sensor rows from the PAMAP2 and HAR datasets
Feature engineering: 6 new features, including acceleration magnitudes (hand, chest, ankle), gyroscope magnitude, composite movement intensity, and a numeric intensity score
Spotify data: merged and deduplicated two Spotify audio-feature datasets by track_id into one recommendation pool of 130K+ songs
Models:
Linear Regression to predict activity intensity (score 1–4)
Random Forest classifier to detect 12 activity types
Recommendation engine: maps each detected activity to tempo, energy, and valence ranges and returns songs ranked by popularity
Results
Model	Result
Linear Regression (intensity)	R² = 0.882, RMSE = 0.316
Random Forest (12 activity classes)	Accuracy 64.0%, F1 = 0.626 (trained on 140,601 rows, tested on 34,897)
Heart rate had a 0.95 correlation with activity intensity and was the strongest predictor (feature importance 0.407), followed by gyroscope magnitude (0.223) and chest acceleration (0.162).
Classifier accuracy is moderate because some activities have similar sensor signatures, but frequent real-time updates make it workable for music recommendations.
Visuals

Sensor analysis dashboard Sensor analysis dashboard

Correlation matrix: heart rate correlates 0.95 with activity intensity Correlation matrix

Heart rate and movement by activity Heart rate and movement by activity

Linear regression: actual vs. predicted intensity Regression actual vs predicted

Recommended music energy by activity Music energy by activity

Real-time recommendation demo output Real-time recommendation demo

Tools

Python · PySpark · Spark SQL · Databricks · Spark MLlib · pandas · Matplotlib · Seaborn

Datasets
PAMAP2 Physical Activity Monitoring: heart rate, accelerometer, gyroscope, and temperature from wrist, chest, and ankle sensors at 100 Hz
Human Activity Recognition (HAR): additional wearable telemetry
Spotify audio features (Kaggle): tempo, energy, valence, danceability, popularity

Datasets are not included in this repository. Download them from the sources above.

Files
File	What it is
IOT_Group_Project.ipynb	Full Databricks notebook: ingestion, cleaning, feature engineering, EDA, models, and recommendation demo
IOT_Final_Project_Report.pdf	Written report with methodology and business impact

Team

Elilta Mihreteab, Yazmyn Aguilar, Eyoel Makonnen, Innocent Kuda Tsenzete
