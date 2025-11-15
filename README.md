# CSV → Excel Converter (Google Colab Project)

This project converts any CSV file into a cleaned and normalized Excel (`.xlsx`) file using **Python, Pandas, and Google Colab**.  
It is useful for data preprocessing, reporting, automation, and simple data transformation tasks.


## 🚀 Features

✔ Upload any CSV file in Google Colab  
✔ Clean and normalize data  
✔ Handle missing values  
✔ Auto-detect & parse date columns  
✔ Rename columns (lowercase + underscores)  
✔ Export cleaned data to Excel (`.xlsx`)  
✔ Download the final Excel file  


## 📁 Project Files

| File | Description |
|------|-------------|
| `csv_to_excel_converter.ipynb` | Main Google Colab notebook containing all code |
| `sample_data.csv` | Sample input CSV used for testing |
| `README.md` | Documentation for the project |


## 📊 Sample CSV Data (Included)

`sample_data.csv` contains example data used to test the converter:

| Name    | Age | Join Date  | Score |
|---------|-----|------------|-------|
| Alice   | 23  | 2023-01-10 | 85.5  |
| Bob     | 30  | 2022-12-05 | 90.0  |
| Charlie | 27  | 2023-02-14 | 78.2  |

You may upload your own CSV file as well.


## 🧪 How the Project Works (Step-by-Step)

### **1. Upload the CSV File**
In the Colab notebook, this code opens a file picker:

```python
uploaded = files.upload()
