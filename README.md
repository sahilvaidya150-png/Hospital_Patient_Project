# 🏥 Hospital Patient Data Analysis

A notebook-based data analysis project using a hospital patient dataset.

## Project contents

- `Hospital_Patient_Dataset.csv` — dataset file
- `Hospital_patient.ipynb` — analysis notebook

## Objective

Use Python data-analysis techniques to inspect the supplied patient dataset, understand its columns and data quality, and explore patterns supported by the available records.

## Technologies

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib / Seaborn (if used in the notebook)

## Analysis workflow

1. Load the CSV dataset.
2. Review shape, column names, data types, and descriptive statistics.
3. Identify missing values and duplicate records.
4. Clean fields where justified and document each change.
5. Perform exploratory analysis and visualize relevant distributions.
6. Summarize findings supported by the dataset.

## Run locally

```bash
git clone https://github.com/sahilvaidya150-png/Hospital_Patient_Project.git
cd Hospital_Patient_Project
python -m pip install pandas numpy matplotlib seaborn jupyter
jupyter notebook Hospital_patient.ipynb
```

## Responsible data use

This repository contains healthcare-related data. Do not attempt to identify individuals, infer sensitive attributes, or use exploratory findings for diagnosis or treatment. Confirm the dataset's source, license, and de-identification status before redistribution or external use.

## Results

Add the notebook's actual findings, chart images, dataset dimensions, and data-quality summary here. Avoid inventing statistics that have not been calculated.

## Future improvements

- Add a dataset dictionary and source citation.
- Add a reproducible `requirements.txt`.
- Export key charts into `images/`.
- Add a concise findings section based on notebook output.
- If modeling is added, document the target, validation strategy, metrics, and clinical limitations.

## Author

**Sahil Vaidya** · [GitHub](https://github.com/sahilvaidya150-png)
