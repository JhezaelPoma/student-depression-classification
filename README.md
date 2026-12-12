# Student Depression Classification

This project compares machine learning models for classifying students’ self-reported depression using the Student Depression Detection Dataset.

## Research question

How accurately can demographic, academic, social, economic, and health-related factors classify self-reported depression among students?

## Dataset

The dataset contains 4,464 student records, 12 predictors, and one binary response variable, `Depression` (Yes/No). It was obtained from the [Student Depression Detection Dataset on Kaggle](https://www.kaggle.com/datasets/mkhoirulmustaqim/student-depression-detection-dataset/data).

The dataset file included in this repository is shared **without modification** under the [Creative Commons Attribution-ShareAlike 4.0 International license (CC BY-SA 4.0)](https://creativecommons.org/licenses/by-sa/4.0/). The dataset’s creator does not endorse this project.

## Methods

A stratified 80/20 split was used to create the training and test sets. Six classifiers were fitted and compared: logistic regression, LASSO logistic regression, K-nearest neighbors, a classification tree, random forest, and radial SVM.

Hyperparameter tuning and model selection used five-fold cross-validation on the training set. The test set was reserved for the final evaluation of the selected model.

## Repository files

- `EDA.Rmd`: data cleaning and exploratory data analysis.
- `Data_analysis.Rmd`: model fitting, tuning, comparison, and test-set evaluation.
- `data/Student_Depression_Dataset.csv`: original dataset file, included without modification.
- `data/Student_Depression_Dataset.xlsx`: original Excel file, if used in the analysis.

## Reproducibility

The analyses were conducted in R using the packages listed in the setup chunks of the R Markdown files. To reproduce the analysis, open the relevant `.Rmd` file in RStudio and knit it. The data file is read from the `data/` folder.

## Attribution

Student Depression Detection Dataset. Available from [Kaggle](https://www.kaggle.com/datasets/mkhoirulmustaqim/student-depression-detection-dataset/data). Licensed under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/).
