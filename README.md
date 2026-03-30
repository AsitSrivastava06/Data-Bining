# Data-Bining
# 🚀 EXPERIMENT – 13  
# DATA BINNING & DATA FORMATTING USING PYTHON  

---

## 👨‍🎓 STUDENT DETAILS  

*Name:* Asit Kumar Srivastava  
*PRN:* 25070123026  
*Batch:* A2  
*Subject:* Exploratory Data Analysis using Python  

---

## 🎯 AIM  

To perform *Data Binning and Data Formatting* using Python libraries and understand their importance in data preprocessing.

---

## 🎓 OBJECTIVES  

* To understand the concept of data preprocessing  
* To implement data binning using pandas  
* To categorize continuous data into discrete groups  
* To perform data formatting operations such as type conversion and string manipulation  
* To analyze structured datasets effectively  

---

## 📚 THEORY  

### 🔹 What is Data Binning?  

Data Binning is a technique used to *group continuous data into discrete intervals (bins)*.  
It helps in:  
* Reducing noise  
* Simplifying data  
* Improving analysis  

In Python, binning is done using:

python
pd.cut()


---

### 🔹 What is Data Formatting?  

Data Formatting refers to transforming raw data into a structured and usable format.

It includes:  
* Changing data types  
* Modifying string formats  
* Rounding numerical values  
* Standardizing data  

---

### 🔹 Libraries Used  

python
import pandas as pd
import numpy as np


---

## 🧠 METHODOLOGY / IMPLEMENTATION  

### 🔸 Step 1: Creating Dataset  

A dataset containing:
- Product
- Price
- Units Sold  

is created using a dictionary and converted into a DataFrame.

---

### 🔸 Step 2: Data Binning (Price Category)

Prices are divided into categories:

python
bins = [0,10000,30000,60000]
labels = ['Low','Medium','High']


Using:

python
pd.cut()


---

### 🔸 Step 3: Data Binning (Units Sold)

Units sold are categorized as:
- Less Sold  
- Moderately Sold  
- Highly Sold  

---

### 🔸 Step 4: Data Formatting  

Operations performed:

* Data type conversion  
python
astype(float)


* String formatting  
python
str.upper()


* Rounding values  
python
round()


---

### 🔸 Step 5: Additional Operations  

* Sorting dataset  
python
sort_values()


* Finding unique values  
python
unique()


---

## 📊 SECOND DATASET IMPLEMENTATION  

A second dataset based on *Food Delivery Orders* is created with:

- Order ID  
- Order Value  
- Delivery Time  
- Distance  

---

### 🔸 Binning Applied  

Order Value →  
* Less Orders  
* Moderate Orders  
* High Orders  

Delivery Time →  
* Less Time  
* Moderate Time  
* High Time  

---

### 🔸 Formatting Applied  

* Distance converted to float  
* Order IDs formatted  
* Data types verified  

---

## ⚙️ KEY FUNCTIONS USED  

python
pd.DataFrame()
pd.cut()
astype()
str.upper()
round()
sort_values()
unique()
value_counts()


---

## 📌 OBSERVATIONS  

* Data binning simplifies continuous data into meaningful categories  
* Categorized data improves readability and analysis  
* Formatting ensures consistency and accuracy  
* Pandas provides efficient tools for preprocessing  

---

## ✅ RESULT  

Data Binning and Data Formatting were successfully implemented using Python.  
The dataset was categorized, formatted, and analyzed effectively.

---

## 📎 SOURCE CODE  

Complete implementation is available in this repository.  
Refer to the notebook for detailed execution.

(Source: 0)

---

## 💡 LEARNING OUTCOMES  

* Understood real-world data preprocessing techniques  
* Learned how to use pandas for data transformation  
* Gained hands-on experience with binning and formatting  
* Improved data analysis skills  

---
