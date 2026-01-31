# Delivery Time Prediction (ML)

## Overview
This project explores how assumptions made during data design influence machine learning models.
A synthetic dataset is created based on realistic delivery-related factors, and a regression model is trained to predict delivery time.

## Problem
Predict delivery time using information available at the time an order is placed.

## Features
- Delivery distance
- Traffic level
- Weather condition
- Order preparation time
- Order size
- Number of active orders

## Target
- Delivery time (in minutes)

## Dataset
- Synthetic, assumption-driven dataset
- Linear relationships between features and target
- Noise added to simulate real-world uncertainty

## Model
- Linear Regression
- Evaluation metric: Mean Absolute Error (MAE)

## Key Learnings
- Data assumptions strongly shape model behavior
- Feature design is as important as model selection
- Synthetic data simplifies real-world complexity

## Future Improvements
- Add contextual features (rider rating, restaurant rating, blocked roads)
- Introduce non-linear relationships
- Experiment with other regression models

## How to Run
Open the notebook and run all cells sequentially.

