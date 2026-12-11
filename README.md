# 🚢 Titanic Dataset - Exploratory Data Analysis (EDA)

An end-to-end Exploratory Data Analysis (EDA) project performed on the classic Titanic dataset using Python. This project focuses on data cleaning, handling missing values, statistical correlation analysis, and visual storytelling to uncover key factors influencing passenger survival.

## 🛠️ Tech Stack & Libraries
* **Language:** Python
* **Data Manipulation:** NumPy, Pandas
* **Data Visualization:** Matplotlib, Seaborn
* **Environment:** Jupyter Notebook / VS Code

## 🔍 Data Cleaning & Preprocessing Steps
1. **Handled Missing Values:**
   * Dropped the `deck` column due to excessive missing values (688 out of 891 rows).
   * Imputed 177 missing values in `age` using the median age (28) and cast it to integer type.
   * Filled 2 missing entries in `embarked` with `"NA"`.
2. **Removed Redundant Features:** Dropped duplicate/derived columns (`embark_town`, `alive`, `who`, `adult_male`, `pclass`) to keep the dataset clean for analysis.

## 📊 Key Analytical Insights
* **Survival Rate:** Overall survival rate stood at **~38.4%** across 891 passengers.
* **Socio-Economic Impact:** Ticket `fare` showed a positive correlation (`+0.26`) with survival, while passenger class (`pclass`) showed a negative correlation (`-0.34`), indicating higher survival chances for 1st-class passengers.
* **Demographics:** Adult males had a strong negative correlation (`-0.56`) with survival, highlighting priority evacuation protocols. Solo travelers (`alone`) also had lower survival rates (`-0.20`) compared to those traveling with family.

## 📈 Visualizations Included
* Passenger Count & Survival Distribution by Gender
* Age Distribution (Histogram with KDE) & Survival Boxplot
* Fare Distribution across Age Groups (Scatter Plot)
* Correlation Matrix Heatmap
* Survival Distribution by Embarkation City (Violin Plot)

## 🚀 How to Run
1. Clone the repository:
   ```bash
   git clone [https://github.com/CodeVansh-22/Titanic-EDA-Python.git](https://github.com/CodeVansh-22/Titanic-EDA-Python.git)
