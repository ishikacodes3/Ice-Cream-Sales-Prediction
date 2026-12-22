# Ice Cream Sales Prediction

## Project Overview
This project uses **Simple Linear Regression** to predict ice cream revenue based on temperature.

The analysis and model development are documented in the Jupyter Notebook:
`ice_cream_sales_prediction.ipynb`

## Dataset
The notebook reads a CSV file named:

`icecream_sales.csv`

The dataset should be placed in the same folder as the notebook. It contains the columns:
- `Temperature` — input feature used to predict revenue
- `Revenue` — target variable

## Project Workflow
1. Load the dataset using Pandas.
2. Explore the data using `head()`, `tail()`, `shape`, `info()`, and `describe()`.
3. Check for missing values and duplicate records.
4. Detect potential outliers in Temperature and Revenue using the IQR method.
5. Visualize distributions with histograms and box plots.
6. Explore the relationship between Temperature and Revenue using a scatter plot.
7. Calculate the Pearson correlation coefficient.
8. Separate the feature (`Temperature`) and target (`Revenue`).
9. Split the data into training and testing sets.
10. Train a Simple Linear Regression model.
11. Generate predictions and compare predicted values with actual revenue.
12. Evaluate the model using MAE, MSE, and RMSE.
13. Examine residuals using plots.

## Technologies and Libraries
- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

## How to Run
1. Clone or download this repository.
2. Make sure `icecream_sales.csv` is in the same folder as the notebook.
3. Install the required libraries:

   ```bash
   pip install -r requirements.txt
   ```

4. Open `ice_cream_sales_prediction.ipynb` in Jupyter Notebook, JupyterLab, or Google Colab.
5. Run the notebook cells.

## Model
The project uses `sklearn.linear_model.LinearRegression` with:
- **Input feature:** Temperature
- **Target:** Revenue
- **Test size:** 20%
- **Random state:** 42

## Evaluation Metrics
The model is evaluated using:
- Mean Absolute Error (MAE)
- Mean Squared Error (MSE)
- Root Mean Squared Error (RMSE)

## Note
This repository contains a learning project demonstrating exploratory data analysis and a basic regression workflow. Model performance depends on the dataset and should be assessed using the evaluation results produced when the notebook is run.
