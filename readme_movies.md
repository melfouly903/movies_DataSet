# Movies Assignment

**A Jupyter Notebook for exploratory data analysis (EDA) and visualization of a movies dataset**

---

## Project Overview

This repository contains `movies_assignment.ipynb`, a self-contained Jupyter Notebook that walks through loading a movies dataset, cleaning and preparing the data, performing exploratory data analysis (EDA), and creating visualizations that help understand relationships such as profitability vs. audience score, critic vs. audience ratings, and profitability trends over time.

The notebook is ideal for students learning data analysis with Python or anyone interested in movie-industry data exploration.

---

## Expected files / repository structure

```
movies_assignment/
├─ movies_assignment.ipynb        # main notebook
├─ data/                          # (recommended) place dataset files here
│  └─ movies.csv                  # example dataset filename (adjust if different)
├─ README.md                      # this file
└─ requirements.txt (optional)    # recommended Python packages
```

> If your dataset file uses a different name or column layout, update the `pd.read_csv()` path inside the notebook.

---

## Typical dataset columns (examples referenced in the notebook)

- `Film` (title)
- `Year`
- `Audience score %`
- `Rotten Tomatoes %` (critic score)
- `Profitability` (numeric indicator)
- `Genre`, `Budget`, `Box Office` (if available)

> The notebook was written based on a dataset with columns like the above. If your dataset has different column names, either rename columns or update the code cells accordingly.

---

## Requirements

- Python 3.8 or newer
- Jupyter / JupyterLab / Google Colab
- Common Python libraries: `pandas`, `numpy`, `matplotlib`, `seaborn`, `scikit-learn` (optional)

Quick install (recommended in a virtual environment):

```bash
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
```

Or create a `requirements.txt` with:

```
pandas
numpy
matplotlib
seaborn
scikit-learn
jupyter
```

---

## How to run

1. Clone the repository or upload the notebook to Google Colab.
2. Ensure the dataset CSV is in the `data/` folder (or change the path in the notebook).
3. Launch Jupyter and open `movies_assignment.ipynb`.
4. Run the cells in order (top → bottom). The notebook is linear and relies on variables created in earlier cells.

Tip: If you see `NameError: name 'df' is not defined`, make sure the cell that reads the CSV file was executed and that the variable is named `df` (or update later cells to use the variable name you chose).

---

## Notebook structure (high level)

1. **Imports & settings** — load libraries and configure plotting.
2. **Load data** — read CSV, preview the first rows.
3. **Data cleaning** — handle missing values, type conversions, trimming columns.
4. **Feature engineering** — create new columns such as `Profitability vs Audience Score %`.
5. **Exploratory analysis & visualizations** — histograms, scatter plots, bar charts, group-by analyses.
6. **(Optional) Modeling** — simple regression/classification examples if included.
7. **Conclusions & next steps** — summary of observations and suggestions for further analysis.

---

## Common edits you might want

- Rename the dataset path to match your local file.
- Add or remove visualizations according to available columns.
- Export cleaned data to `data/clean_movies.csv` after preprocessing.
- Add a `requirements.txt` or binder/Colab badge for reproducibility.

---

## Contributing

Feel free to open issues or pull requests. Suggested improvements:

- Add unit tests for cleaning functions
- Provide a `requirements.txt` or `environment.yml`
- Add a brief summary notebook cell with final numeric insights

---

## License

This project is provided under the **MIT License** — adapt and reuse freely.

---

## Contact

If you want help tailoring the README or creating `requirements.txt`, `LICENSE`, or adding badges for GitHub, tell me what you want and I will update the files accordingly.

