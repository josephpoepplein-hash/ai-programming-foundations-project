# AI Programming Foundations Project

This project builds a complete, reproducible data workflow in Python using the
Titanic passenger dataset. The notebook loads and validates the data, cleans it
with documented reusable functions, explores survival patterns, and presents
three labeled visualizations with plain-language interpretation. It is designed
as a clean foundation for later machine learning work in the capstone.

**GitHub repository:** https://github.com/josephpoepplein-hash/ai-programming-foundations-project

## Dataset

Titanic — Machine Learning from Disaster (Kaggle):
https://www.kaggle.com/c/titanic/data

The file used in this project is `titanic.csv` (891 rows, 12 columns), included
in this repository next to the notebook.

## How to Run the Project

1. Clone this repository and open a terminal in the project folder.
2. Create and activate a virtual environment (optional but recommended):

   ```bash
   python -m venv .venv
   source .venv/bin/activate
   ```

3. Install the dependencies:

   ```bash
   pip install -r requirements.txt
   ```

4. Open and run the notebook:

   ```bash
   jupyter notebook data_workflow.ipynb
   ```

   Then run all cells from top to bottom. The notebook loads `titanic.csv`
   using a relative path, so keep the CSV in the same folder as the notebook.

## Repository Structure

```text
ai-programming-foundations-project/
├── data_workflow.ipynb   # Complete data workflow notebook
├── titanic.csv           # Dataset (891 rows, 12 columns)
├── module_summary.pdf    # Written summary report
├── requirements.txt      # Pinned Python dependencies
├── README.md             # This file
└── .gitignore
```
