# Predicting Wildfire Size Using Weather, Environmental, and Geographic Factors

## Project Overview

This project uses historical wildfire data from the contiguous United States to predict wildfire size using weather, environmental, and geographic factors.

The project uses five years of wildfire records (2016–2020) from the FPA FOD-Attributes Version 1.0 dataset.

The main objective is to develop a machine learning model that predicts wildfire size based on available information about each fire and its surrounding environment.

The project uses a `HistGradientBoostingRegressor` model and compares its performance against simpler mean and median baseline models.

The target variable is:

```python
LOG_FIRE_SIZE = log(1 + FIRE_SIZE)
```

The logarithmic transformation helps handle the large differences in wildfire sizes.

## Repository Contents

- **`Wildfire_Final_Reproducibility.ipynb`**: Jupyter notebook containing the complete data cleaning, preprocessing, exploratory analysis, model training, evaluation, and feature importance workflow.To reproduce the results, upload the notebook and all five required CSV files to Jupyter CodeBench, then execute the notebook cells in order.(or copy the codes) The notebook may take approximately 5 minutes to run, depending on the computing environment.
- **`README.md`**: Project description and instructions for downloading the dataset and reproducing the analysis.
- **`requirements.txt`**: List of Python libraries required to run the project.

The five annual CSV files are hosted separately on Google Drive because of their large file sizes.

# Dataset Instructions

## Dataset Source

This project uses the **FPA FOD-Attributes Version 1.0** dataset, containing historical wildfire records from the contiguous United States.

The original CSV files are hosted on Google Drive because of their large file sizes.

### Google Drive Download

[Download the wildfire datasets from Google Drive](https://drive.google.com/drive/folders/1zt1txYihX1nGxta_l2XfbcKszjL-qc0u?usp=drive_link)

## Google Drive Security Notice

Because the dataset files are large, Google Drive may display a warning stating that it cannot scan the files for viruses before downloading.

This warning is related to Google's file-scanning limitations for large files and does not necessarily indicate that the files contain malware.

The files were scanned using antivirus software, and no threats were detected. However, users should follow their own institution's security practices when downloading external files.


### Alternative Download Source

The original dataset can also be downloaded directly from Zenodo:

[Download FPA FOD-Attributes Version 1.0 from Zenodo](https://zenodo.org/records/8381129)
The datasets were downloaded on November 8 5:32pm.

## Required Files

Download all five annual CSV files:

- `2016_FPA_FOD_cons.csv`
- `2017_FPA_FOD_cons.csv`
- `2018_FPA_FOD_cons.csv`
- `2019_FPA_FOD_cons.csv`
- `2020_FPA_FOD_cons.csv`

## Dataset Documentation and Column Descriptions

For a more detailed explanation of the dataset variables and what the individual columns represent, refer to the supplementary documentation:

[FPA FOD-Attributes Supplementary Information (PDF)](https://essd.copernicus.org/articles/16/3045/2024/essd-16-3045-2024-supplement.pdf)

This document provides additional information about the dataset attributes and their definitions.


Software Requirements

The project uses Python and the following libraries:

pandas

numpy

matplotlib

scikit-learn

Jupyter Notebook or Jupyter CodeBench is needed to execute the notebook.

To install the required Python libraries, run the following command in a notebook cell:

%pip install pandas numpy matplotlib scikit-learn


## Instructions for Using the Dataset

1)Download all five required CSV files using the Google Drive link provided above.

2)Open the Jupyter environment where the project notebook will be executed.

3)Upload all five CSV files into the notebook's current working directory.

4)Make sure the CSV files are accessible from the notebook before running the code.

5)Open Wildfire_Final_Reproducibility.ipynb and execute the notebook cells in order.

## Reproducibility

The Jupyter notebook, `Wildfire_Final_Reproducibility.ipynb`, contains the complete analysis workflow:

1. Loading and combining the five annual CSV files.
2. Cleaning the data and selecting predictors.
3. Creating the `LOG_FIRE_SIZE` target variable.
4. Splitting the data chronologically into training, validation, and test sets.
5. Calculating imputation medians using training data only.
6. Tuning the HistGradientBoosting model using 2019 validation data.
7. Refitting the selected model using 2016–2019 data.
8. Evaluating model performance on the 2020 test data.
9. Comparing the model against mean and median baselines.
10. Analyzing prediction errors and permutation feature importance.

To reproduce the results, download all five CSV files from the Google Drive link above, upload them into the same Jupyter working directory as the notebook, install the required dependencies, and execute the notebook cells in order.

## Dataset Acknowledgment

**Dataset:** FPA FOD-Attributes Version 1.0  
**Original source:** Zenodo  
**License:** Creative Commons Attribution 4.0 International (CC BY 4.0)
