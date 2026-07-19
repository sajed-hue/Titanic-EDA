# Titanic Exploratory Data Analysis

A documented exploratory data analysis of the Titanic passenger dataset using Python, pandas, Seaborn, and Matplotlib.

## Project Overview

This project examines the structure, quality, and main patterns in the Titanic dataset. It focuses on missing-value treatment, descriptive statistics, passenger-class survival rates, age distribution, and the relationship between age and fare.

The notebook is written as a reproducible analysis with clear headings, methodological justifications, interpretations, limitations, and suggested next steps.

## Objectives

- Inspect the dataset structure and variable types.
- Identify and handle missing values using justified methods.
- Summarize important numerical variables.
- Compare survival rates across passenger classes.
- Visualize passenger age and ticket fare patterns.
- Communicate findings without making unsupported causal claims.

## Repository Structure

```text
Titanic-EDA/
├── Titanic_EDA_Documented.ipynb   # Main documented analysis notebook
├── README.md                       # Project documentation
└── requirements.txt                # Python dependencies
```

## Dataset

The project uses the public Titanic CSV hosted in the Data Science Dojo GitHub repository. The notebook loads the dataset directly from this URL:

```text
https://raw.githubusercontent.com/datasciencedojo/datasets/master/titanic.csv
```

The dataset contains 891 passenger records and 12 columns, including survival status, passenger class, sex, age, family counts, fare, cabin, and embarkation port.

## Data Cleaning Decisions

- Missing `Age` values are filled with the median because the median is less sensitive to extreme values than the mean.
- Missing `Embarked` values are filled with the mode because the variable is categorical and only two records are missing.
- `Cabin` is not imputed because most values are missing; simple replacement would add weakly supported information.

## Key Findings

- Approximately 38.4% of passengers survived.
- Survival rate differs strongly by passenger class:
  - First class: approximately 63.0%.
  - Second class: approximately 47.3%.
  - Third class: approximately 24.2%.
- Most passengers were young or middle-aged adults.
- Ticket fare is strongly right-skewed and includes large outliers.
- Age and fare do not show a strong simple linear relationship.

These findings describe associations in the dataset and should not be interpreted as proof of causation.

## Technologies

- Python 3
- Jupyter Notebook
- pandas
- Matplotlib
- Seaborn

## Installation

Clone the repository and enter the project directory:

```bash
git clone https://github.com/YOUR-USERNAME/Titanic-EDA.git
cd Titanic-EDA
```

Create and activate a virtual environment:

### Windows PowerShell

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
```

### macOS or Linux

```bash
python3 -m venv .venv
source .venv/bin/activate
```

Install the required packages:

```bash
pip install -r requirements.txt
```

## Usage

Start Jupyter Notebook:

```bash
jupyter notebook
```

Open `Titanic_EDA_Documented.ipynb`, then run the cells from top to bottom.

## Limitations

- Median imputation creates an artificial concentration at the median age.
- The analysis does not control for relationships among multiple variables.
- Cabin information is highly incomplete.
- The notebook is exploratory and does not include a predictive model.

## Future Improvements

- Analyze survival by sex and age group.
- Examine interactions between class and sex.
- Create family-size, title, and deck features.
- Apply a logarithmic transformation to fare.
- Build and evaluate a classification model.

## Author

**Sajed Kittanh**

## License

This project is intended for educational and portfolio use. Add a license file if you plan to define formal reuse permissions.
