# Iris Dataset Analysis Using Python and Google Colab

## 1. Project Description
This project focuses on analyzing the Iris flower dataset using Python. Pandas is used for data loading and cleaning, while Matplotlib is used to create visualizations.

## 2. Dataset Source
**Source:** UCI Machine Learning Repository

**Dataset Link:** https://archive.ics.uci.edu/dataset/53/iris

The dataset contains 150 records of Iris flowers belonging to three different species.

## 3. Dataset Information

| Column Name | Description |
|---|---|
| sepal_length | Length of the sepal |
| sepal_width | Width of the sepal |
| petal_length | Length of the petal |
| petal_width | Width of the petal |
| species | Type of Iris flower |

## 4. Technologies Used
- Python
- Google Colab
- Pandas
- Matplotlib

## 5. Data Processing
- Loaded the CSV dataset using `pd.read_csv()`.
- Handled the missing column headings by assigning column names.
- Checked for missing values.
- Removed empty rows.
- Removed unwanted spaces from species names.
- Saved the cleaned dataset as `iris_cleaned.csv`.

## 6. Data Visualization

Two charts were created:

1. **Iris Flower Species Count:** Displays the number of flowers in each species.
2. **Petal Length Comparison:** Compares petal lengths among the three Iris species.

## 7. Findings and Observations
- The dataset contains 150 flower records.
- There are three species: Setosa, Versicolor and Virginica.
- Each species contains 50 records.
- Petal lengths vary among the three species.
- Data visualization helps compare the flower measurements.

## 8. Project Files
- `Iris_Analysis.ipynb` – Google Colab notebook containing Python code and outputs.
- `iris_cleaned.csv` – Cleaned Iris dataset.
- `README.md` – Project documentation.

## 9. Conclusion
This project demonstrates how Python can be used to load, clean, analyze and visualize a public dataset. Pandas and Matplotlib make data analysis simple and effective.
