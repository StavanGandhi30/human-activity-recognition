# Human Activity Recognition from Wearable Sensor Data

This project classifies human activities from smartphone inertial sensor signals using classical machine learning and deep learning models. The dataset used is the UCI Human Activity Recognition Using Smartphones dataset.

## Overview

Human activity recognition is a time-series classification problem with applications in mobile sensing, fitness tracking, rehabilitation, and health monitoring. Each input sample is a sensor window with 128 time steps and 9 accelerometer/gyroscope signal channels.

The goal is to classify each window into one of six activities:

- Walking
- Walking Upstairs
- Walking Downstairs
- Sitting
- Standing
- Laying

## Models Tested

The project compares several models:

- Random Forest baseline
- Small 1D CNN
- 1D CNN
- BiLSTM
- CNN-LSTM
- CNN-LSTM with Attention
- Transformer Encoder

## Results

The best-performing model was the 1D CNN.

| Model | Accuracy | Macro F1 |
|---|---:|---:|
| 1D CNN | 0.9237 | 0.9237 |
| Small CNN | 0.8887 | 0.8890 |
| BiLSTM | 0.8897 | 0.8883 |
| CNN-LSTM | 0.8663 | 0.8710 |
| Random Forest | 0.8527 | 0.8512 |
| Transformer Encoder | 0.7034 | 0.6887 |
| CNN-LSTM-Attention | 0.2372 | 0.1239 |

## Key Findings

The 1D CNN performed best, suggesting that local temporal motion patterns are highly informative for this dataset. More complex models such as CNN-LSTM, attention-based models, and Transformer-style models did not outperform the simpler CNN under the current training setup.

The most common errors occurred between activities with similar sensor patterns, especially Sitting and Standing.

## Dataset

Dataset: UCI Human Activity Recognition Using Smartphones

The dataset is not included in this repository. Download it from the UCI Machine Learning Repository and place it in a local `data/` folder.

Expected structure:

```text
data/UCI HAR Dataset/
├── train/
├── test/
├── activity_labels.txt
└── features.txt