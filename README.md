# Elevator-Tracker

## Overview

Elevator Tracker is a computer vision-based system designed to improve elevator accessibility and reduce waiting times in multi-floor buildings. The system monitors crowd density near elevators and identifies elevator panel numbers in real time, helping users choose the most efficient elevator and optimize movement throughout a building.

## Features

* Real-time people counting using computer vision
* Elevator panel number recognition
* Crowd density estimation near elevators
* Faster route and elevator selection assistance
* Built using Python and OpenCV

## Technologies Used

* Python
* OpenCV
* TensorFlow/Keras
* NumPy
* Pandas

## Project Workflow

1. Capture video feed from cameras positioned near elevators.
2. Detect and count people waiting near each elevator.
3. Recognize elevator panel numbers using a trained digit recognition model.
4. Estimate crowd density and elevator availability.
5. Provide insights to help users select the most efficient elevator.

### Train the Digit Recognition Model

The trained model file (`model1.h5`) is not included in this repository due to file size limitations.

Please run the provided Jupyter Notebook (`.ipynb`) on your local machine to train the model and generate the `model1.h5` file before executing the main application.

### Dataset

The `mnist_train.csv` dataset has not been uploaded yet.

I will update this repository with:

* The dataset download instructions
* A link to the corresponding Kaggle dataset

Once available, place the dataset in the project directory before training the model.

## Future Improvements

* Real-time dashboard for elevator monitoring
* Multi-camera support
* Mobile application integration
* Predictive wait-time estimation using historical data

## Note

If you encounter errors related to missing files (`model1.h5` or `mnist_train.csv`), please generate the model using the notebook and obtain the dataset once the Kaggle link is added to the repository.
