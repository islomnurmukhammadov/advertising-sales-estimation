# Advertising Sales Estimation

A Machine Learning project focused on estimating sales based on advertising expenditure across TV, Radio, and Newspaper channels.

The project explores how Feature Engineering and Cross-Validation can improve Linear Regression performance and support reliable model selection.

## Project Highlights

| Metric | Result |
|---|---:|
| Best Model | V4 |
| Test R² Score | 93.61% |
| Cross-Validation Mean | 92.48% |
| Standard Deviation | 1.89% |
| Evaluated Models | 4 |
| Cross-Validation Folds | 5 |

## Project Objectives

- Analyze the relationship between advertising expenditure and sales.
- Identify meaningful features through correlation analysis.
- Explore different Feature Engineering techniques.
- Train and evaluate multiple regression models.
- Select the best-performing model using Cross-Validation.

## Technologies & Libraries

- **Python** — Programming language
- **NumPy** — Numerical computing
- **Pandas** — Data manipulation and analysis
- **Matplotlib** — Data visualization
- **Seaborn** — Statistical visualization
- **Scikit-learn** — Machine Learning
- **Google Colab** — Development environment

## Dataset

The dataset contains advertising expenditure across three marketing channels and their corresponding sales values.

| Feature | Description |
|---|---|
| TV | Television advertising expenditure |
| Radio | Radio advertising expenditure |
| Newspaper | Newspaper advertising expenditure |
| Sales | Target variable representing sales |

## Exploratory Data Analysis

Correlation analysis was performed to understand the linear relationship between advertising features and sales.

| Feature | Correlation with Sales |
|---|---:|
| TV_Radio | 0.939003 |
| Total | 0.924917 |
| TV | 0.901208 |
| TV² | 0.846444 |
| Interaction | 0.831636 |
| Radio² | 0.353674 |
| Radio | 0.349631 |
| Newspaper | 0.157960 |

Television advertising demonstrated the strongest individual linear relationship with sales, while the combined TV and Radio feature achieved the highest correlation.

## Feature Engineering

Several mathematical transformations were explored to capture additional relationships within the dataset.

| Engineered Feature | Formula |
|---|---|
| Total | TV + Radio + Newspaper |
| TV_Radio | TV + Radio |
| Interaction | TV × Radio |
| TV² | TV × TV |
| Radio² | Radio × Radio |

These features were evaluated to determine whether they could improve model performance.

## Machine Learning Workflow

1. Data exploration
2. Data preprocessing
3. Correlation analysis
4. Feature engineering
5. Train-test splitting
6. Linear Regression training
7. Model evaluation
8. 5-Fold Cross-Validation
9. Model comparison and selection

## Model Architecture

Four Linear Regression models were developed using different feature combinations.

| Model | Features |
|---|---|
| V1 | TV, Radio, Newspaper |
| V2 | TV, Radio |
| V3 | TV_Radio |
| V4 | TV, Radio, Interaction, TV², Radio² |

The dataset was divided into training and testing sets using an 80/20 split.

## Model Performance

| Model | Test R² Score | CV Mean | CV Std |
|---|---:|---:|---:|
| V1 | 89.73% | 88.89% | 2.49% |
| V2 | 89.84% | 89.13% | 2.51% |
| V3 | 86.56% | 87.09% | 2.03% |
| **V4** | **93.61%** | **92.48%** | **1.89%** |

## Best Performing Model

**V4 — Linear Regression with Feature Engineering**

The fourth model achieved the highest test R² score, the highest mean Cross-Validation score, and the lowest Cross-Validation standard deviation.

- **Test R² Score:** 93.61%
- **Cross-Validation Mean:** 92.48%
- **Standard Deviation:** 1.89 percentage points
- **Improvement over V1:** +3.88 percentage points

The results demonstrate that polynomial features and interaction terms can help Linear Regression capture more complex relationships within the data.

## Key Findings

- TV advertising has the strongest individual linear relationship with sales.
- A higher correlation does not necessarily guarantee better model performance.
- Combining features through simple addition may result in information loss when replacing the original features.
- Polynomial and interaction features can improve regression performance.
- Cross-Validation provides a more comprehensive assessment of model performance than a single train-test split.

## Getting Started

To explore this project:

1. Clone or download the repository.
2. Open the Jupyter Notebook in Google Colab or Jupyter Notebook.
3. Install the required Python libraries if necessary.
4. Load the dataset.
5. Run the notebook cells in order.

### Required Libraries

    pip install numpy pandas matplotlib seaborn scikit-learn

## Future Improvements

- Hyperparameter tuning
- Regularization with Ridge and Lasso
- Residual analysis
- Additional regression algorithms
- Evaluation on new, unseen datasets
- Model deployment through a REST API

## Conclusion

This project demonstrates a practical Machine Learning workflow, from exploratory data analysis to regression model evaluation and selection.

By applying Feature Engineering and Cross-Validation, the best evaluated model achieved an R² score of 93.61%, with consistent performance across validation folds.

The project represents a practical step in my journey toward Artificial Intelligence and Machine Learning engineering.

---

**Developed as part of my Machine Learning learning journey.**
