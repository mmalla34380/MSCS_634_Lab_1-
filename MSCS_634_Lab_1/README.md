# Lab 1: Data Visualization, Data Preprocessing, and Statistical Analysis Using Python

### Name: Mohan Malla
### Course: MSCS 634 – Data Analysis and Visualization  
### Instructor:   
### Date: 
---

## 🧠 Overview
This lab focuses on exploring a dataset through **data visualization, preprocessing, and statistical analysis** using Python in **Jupyter Notebook**.  
The primary goal is to understand the structure of the data, identify patterns through visualizations, clean the dataset, and apply statistical methods to summarize and interpret key characteristics.

The lab was implemented using:
- **Python 3**
- **Jupyter Notebook**
- **Libraries:** Pandas, NumPy, Matplotlib, Seaborn, and Scikit-learn

---

## 📊 Dataset Information
**Dataset Used:** `sales_data.csv`  
**Source:** [Kaggle – Sample Sales Data](https://www.kaggle.com/datasets/kyanyoga/sample-sales-data)  

This dataset contains information about product sales, including:
- `OrderDate`: Date of purchase  
- `Region`: Geographical sales region  
- `ItemType`: Category of product  
- `UnitsSold`: Quantity sold  
- `UnitPrice`: Price per unit  
- `TotalRevenue`: Total revenue per transaction  

The dataset was selected because it provides a meaningful structure for demonstrating numerical and categorical analyses, trend visualization, and correlation insights.

---

## 🧩 Step-by-Step Summary

### **Step 1: Data Collection**
- Loaded the dataset using **Pandas** into a DataFrame.  
- Displayed the first few records using `.head()` to confirm successful import.  
- Verified the structure and column data types.

### **Step 2: Data Visualization**
Several visualizations were created using **Matplotlib** and **Seaborn**:
- **Scatter Plot:** Showed a positive relationship between `Unit Price` and `Total Revenue`.  
- **Histogram:** Revealed that total revenues are right-skewed, with most transactions in the lower range.  
- **Box Plot:** Identified several outliers in high-revenue transactions.  
- **Bar Chart:** Compared average revenue across different product categories.

These plots helped to visually identify trends, patterns, and anomalies in the data.

### **Step 3: Data Preprocessing**
Performed several cleaning and transformation steps:
1. **Handling Missing Values:**  
   - Detected null values using `.isnull().sum()`.  
   - Replaced missing numerical values with the mean and dropped rows with missing categorical data.  

2. **Outlier Detection and Removal:**  
   - Applied the **Interquartile Range (IQR)** method to detect extreme revenue values.  
   - Removed rows outside acceptable limits to ensure better model reliability.

3. **Data Reduction:**  
   - Reduced dataset size by 50% using random sampling.  
   - Dropped non-essential columns such as `Address` and `Phone` to improve processing speed.

4. **Data Scaling and Discretization:**  
   - Used **Min-Max Scaling** to normalize numeric columns.  
   - Categorized customer ages into four groups: Youth, Adult, Middle-Aged, and Senior.

### **Step 4: Statistical Analysis**
Computed key statistical measures to summarize and understand data characteristics:

#### **1. Overview**
Used `.info()` and `.describe()` to display data types, non-null counts, and summary statistics.

#### **2. Central Tendency**
Calculated:
- **Mean, Median, Mode, Min, Max** for numerical columns.
- These measures highlighted that revenue distribution was slightly skewed toward higher values.

#### **3. Dispersion**
Computed:
- **Range, Variance, Standard Deviation, and IQR**
- Results indicated moderate variability across sales regions and revenue levels.

#### **4. Correlation Analysis**
- Generated a correlation matrix using `.corr()` and visualized it with a heatmap.
- Found strong positive correlation between `Unit Price` and `Total Revenue`.

---

## 📈 Key Insights
1. Higher unit prices are directly associated with higher total revenue.  
2. Data contained some outliers that significantly influenced the mean and variance of revenue.  
3. Normalization improved the interpretability of numeric variables.  
4. Categorical groupings (e.g., region, item type) revealed varying sales trends that can inform business decisions.

---

## ⚙️ Tools & Libraries
| Tool/Library | Purpose |
|---------------|----------|
| **Python (v3.10+)** | Core programming language |
| **Jupyter Notebook** | Interactive development environment |
| **Pandas** | Data manipulation and analysis |
| **NumPy** | Mathematical operations |
| **Matplotlib & Seaborn** | Data visualization |
| **Scikit-learn** | Data scaling and transformation |

---

## 🧾 Challenges and Decisions
- **Challenge:** Handling missing and inconsistent data entries in the dataset.  
  **Decision:** Used mean imputation for numerical features and dropped rows with incomplete categorical values.

- **Challenge:** Large variation in revenue values.  
  **Decision:** Outliers were removed using the IQR method to achieve more robust statistical summaries.

- **Challenge:** Deciding which columns to retain for analysis.  
  **Decision:** Columns unrelated to the objective (e.g., address, phone) were removed to simplify data structure.

---

## 🗂️ Repository Structure
📁 MSCS_634_Lab_1
├── Lab1_Data_Visualization_and_Analysis.ipynb
├── sales_data.csv
├── README.md
└── /screenshots
├── step1_data_head.png
├── step2_visualizations.png
├── step3_preprocessing.png
├── step4_statistics.png