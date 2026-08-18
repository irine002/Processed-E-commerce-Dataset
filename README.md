# Processed E-commerce Dataset

## Overview

This project processes e-commerce data using Python and Pandas.

The project uses three CSV datasets:

* Orders
* Customers
* Products

The datasets are combined and transformed to create a clean and meaningful processed e-commerce dataset.

## Objectives

The main objectives of this project are:

* Load the Orders, Customers, and Products datasets using Pandas.
* Combine related datasets using `merge()`.
* Demonstrate combining DataFrames using `concat()`.
* Use `apply()` to create a useful calculated column.
* Convert the order date into DateTime format.
* Extract information such as year, month, day, and day of the week.
* Create a clean final DataFrame.
* Export the processed dataset as a CSV file.

## Processing Steps

1. Loaded the three CSV files using `pd.read_csv()`.
2. Explored the datasets using `head()`, `shape`, `info()`, and column information.
3. Checked the datasets for missing values.
4. Merged the Orders and Customers datasets using `Customer_ID`.
5. Merged the resulting dataset with Products using `Product_ID`.
6. Used `concat()` to demonstrate combining DataFrames.
7. Used `apply()` to calculate `Total_Amount` using `Quantity × Unit_Price`.
8. Converted `Order_Date` to DateTime format using `pd.to_datetime()`.
9. Extracted the order year, month, month name, day, and day of the week.
10. Organized the information into a clean final DataFrame.
11. Checked for missing values and duplicate rows.
12. Exported the final processed dataset as `processed_ecommerce.csv`.

## Pandas Functions and Operations Used

* `pd.read_csv()`
* `pd.merge()`
* `pd.concat()`
* `.apply()`
* `pd.to_datetime()`
* `.dt.year`
* `.dt.month`
* `.dt.month_name()`
* `.dt.day`
* `.dt.day_name()`
* `.to_csv()`

## Dataset Columns

### Orders

* `Order_ID`
* `Order_Date`
* `Customer_ID`
* `Product_ID`
* `Quantity`
* `Payment_Method`
* `Order_Status`

### Customers

* `Customer_ID`
* `Customer_Name`
* `City`
* `Region`
* `Membership_Type`

### Products

* `Product_ID`
* `Product_Name`
* `Category`
* `Unit_Price`
* `Brand`

## Files in This Repository

* `Day9_Orders.csv` — Original Orders dataset
* `Day9_Customers.csv` — Original Customers dataset
* `Day9_Products.csv` — Original Products dataset
* `processed_ecommerce.ipynb` — Google Colab notebook containing the data processing steps
* `processed_ecommerce.csv` — Final processed e-commerce dataset
* `README.md` — Project documentation

## Tools Used

* Python
* Pandas
* Google Colab
* GitHub

## Conclusion

The three e-commerce datasets were successfully combined and processed using Pandas. The final dataset contains order, customer, and product information along with calculated and DateTime-based columns. The processed data was exported as a CSV file for further analysis.
