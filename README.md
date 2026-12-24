# Iris Flower Classification

A CodeAlpha machine learning project that predicts Iris species from four sepal and petal measurements using a Random Forest classifier.

## Results

The model achieved **90% accuracy** on a stratified 30-record test set (80/20 split, random seed 42).

![Confusion matrix](visualizations/confusion_matrix.png)

## Project files

- `CodeAlpha_Iris_Flower_Classification.ipynb` — analysis, training, evaluation and prediction
- `Iris.csv` — input dataset
- `models/iris_model.pkl` — trained model
- `visualizations/` — species distribution, confusion matrix and feature importance plots
- `requirements.txt` — Python dependencies

## Run locally

1. Install Python and open a terminal in this project folder.
2. Run `pip install -r requirements.txt`.
3. Run `jupyter notebook`.
4. Open the notebook and run all cells from top to bottom.

The notebook saves the trained model and PNG plots in the folders shown above.

## Measurements

The model uses sepal length, sepal width, petal length and petal width in centimeters. The last notebook cell demonstrates a prediction for a new flower.
