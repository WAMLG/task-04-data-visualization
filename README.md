# Task 4: Data Visualization

## Description

This project focuses on creating visualizations from a cleaned e-commerce order dataset.

The main goal is to communicate important business insights clearly using charts and graphs.

This task helps understand product revenue, monthly revenue trends, payment method usage, order status distribution, referral source performance, coupon usage, and outliers.

## Project Files

```text
task-04-data-visualization/
│
├── README.md
├── requirements.txt
├── data/
│   └── processed/
│       └── cleaned_orders.csv
├── notebooks/
│   └── 04_data_visualization.ipynb
└── outputs/
    └── figures/
```

## Visualizations Created

- Revenue by product
- Monthly revenue trend
- Order status distribution
- Payment method usage
- Revenue by referral source
- Coupon usage
- Total price distribution
- Total price outlier boxplot
- Cancelled and returned orders by product

## Technologies Used

- Python
- Pandas
- Matplotlib
- Jupyter Notebook

## How to Run

### 1. Create a virtual environment

```bash
python -m venv .venv
```

### 2. Activate the virtual environment

For Windows PowerShell:

```bash
.\.venv\Scripts\Activate.ps1
```

### 3. Install required packages

```bash
pip install -r requirements.txt
```

### 4. Run Jupyter Notebook

```bash
jupyter notebook
```

Open this notebook:

```text
notebooks/04_data_visualization.ipynb
```

Run the notebook cells from top to bottom.

## Input Dataset

The cleaned dataset is used from:

```text
data/processed/cleaned_orders.csv
```

## Output

The generated chart images are saved inside:

```text
outputs/figures/
```

## Author

Your Name