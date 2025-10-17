#  Titanic Data Analysis: Exploratory Data Analysis (EDA)

This project performs a comprehensive Exploratory Data Analysis (EDA) on the classic **Titanic dataset** to uncover the primary factors that influenced passenger survival. The analysis uses Python's data science stack, focusing on data manipulation and visualization.

##  Project Stack

* **Pandas:** Used for data cleaning, preparation, feature engineering, and statistical analysis (e.g., calculating survival rates).
* **Seaborn & Matplotlib:** Used for generating informative statistical visualizations (e.g., bar plots, histograms) to easily interpret the data.
* **Dataset Source:** The built-in `titanic` dataset available in the Seaborn library.

##  Key Findings & Insights

The analysis confirms the famous "women and children first" policy, alongside a significant social class bias.

### 1. Gender and Class were Dominant Factors

The most significant predictor of survival was the combination of **Gender** and **Passenger Class (`pclass`/`class`)**.

Factor               Survival            Rate,Insight
Overall               38.4%              Only about one-third of passengers survived.
Female                74.2%              Females were nearly four times more likely to survive than males.
First Class           63.0%              Survival rate decreased dramatically with lower class tickets.
First Class Female    96.8%              Almost all women in the highest class survived.
Third Class Male      13.5%              This group had the lowest chance of survival.

### 2. Age Distribution

* The age distribution plot (histogram) shows a clear spike in survival for **very young children** .
* Adults between 20 and 40 made up the largest group of non-survivors.

### 3. Family Status

* Passengers who were **not traveling alone** (i.e., had family/spouses/children aboard) had a slightly higher survival rate (**50.5%**) compared to those traveling alone (**30.3%**).

## Repository Contents

* **`Titanic_EDA.ipynb`:** The main Jupyter Notebook file containing all the code:
    * Data Loading and Initial Inspection
    * Handling Missing Values (Imputation for 'age', 'embarked', 'embark_town'; Dropping 'deck')
    * Feature Engineering (`Has_Family`)
    * Detailed Statistical Analysis using Pandas `groupby()`
    * Data Visualization (Count Plots, Bar Plots, Histograms) using Seaborn and Matplotlib.

