# MLbasics: Data Preprocessing

This project provides a hands-on introduction to essential data preprocessing techniques in machine learning using Python and popular libraries.

## Topics Covered

- Handling Missing Values (NA)
- Handling Outliers
- Label Encoding vs One-Hot Encoding
- Standardization vs Normalization

## Getting Started

1. Open `datapreprocessing.ipynb` in Jupyter Notebook or VS Code.
2. Follow the notebook cells to learn and experiment with each preprocessing technique.

## Requirements

- Python 3.x
- pandas
- numpy
- matplotlib
- scikit-learn
- tensorflow (optional, for advanced tasks)

Install dependencies with:
```bash
pip install pandas numpy matplotlib scikit-learn tensorflow
```

## Usage

- Explore the notebook to understand how to handle missing values, outliers, and perform encoding and scaling.
- Modify the code cells to try with your own datasets.

## Encoding Techniques

### One-Hot Encoding
- Creates a dense binary vector for each category.
- Used for nominal data where categories are unranked (e.g., Gender, City, Department, Blood Type).
- Example: Male [0 0 1], Female [0 1 0], Other [1 0 0].
- You cannot sort or rank these categories meaningfully.

### Label Encoding
- Used for ordinal data where the rank of categories matters (e.g., Shirt Size, Satisfaction, Risk Level, Education Level).
- Example: Rich: 1, Poor: 2, Broke: 3.
- You can sort or rank these categories, but the distance between them is not consistent.


