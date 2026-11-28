# Lab 8 – Data Visualization with Matplotlib & Seaborn

Visualizing the **Titanic** dataset from Kaggle using Python, Pandas, Matplotlib and Seaborn in a Jupyter Notebook.

## Dataset
- **Source:** [Kaggle – Titanic: Machine Learning from Disaster](https://www.kaggle.com/c/titanic/data)
- **File used:** `data/train.csv` (891 passengers, 12 columns)

## Data cleaning
- Dropped `Cabin` (mostly missing)
- Filled missing `Age` with the median age for each sex and class group
- Filled missing `Embarked` with the most common port
- Removed duplicate rows and added readable label columns

## Visualizations

### 1. Pie chart – Overall survival (Matplotlib)
![Survival pie chart](images/01_survival_pie_chart.png)

### 2. Grouped bar chart – Survival rate by class and sex (Seaborn)
![Survival by class and sex](images/02_survival_by_class_sex_bar.png)

### 3. Histogram – Age distribution by survival (Matplotlib)
![Age distribution](images/03_age_distribution_histogram.png)

### 4. Heatmap – Feature correlations (Seaborn)
![Correlation heatmap](images/04_correlation_heatmap.png)

## How to run
```bash
conda create --name info5100 python
conda activate info5100
pip install -r requirements.txt
jupyter notebook Titanic_Data_Visualization.ipynb
```

## Project structure
```
titanic-visualization/
├── data/
│   └── train.csv
├── images/                     # exported charts
├── Titanic_Data_Visualization.ipynb
├── requirements.txt
└── README.md
```
