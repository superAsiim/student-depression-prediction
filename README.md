# Student Depression Prediction

Applied Machine Learning course project (CCDS 322) that predicts whether a student is depressed from academic, lifestyle and personal-background features.

**Author:** Asim Alharshni

> This is a learning project. The model is meant only as a possible support tool for counselors, not as a medical diagnosis.

## Dataset

The Student Depression Dataset (`data/Student Depression Dataset.xlsx`) has 27,901 student records with 18 columns. The target is `Depression` (1 = depressed, 0 = not depressed), and the classes are split 58.5% depressed to 41.5% not depressed.

## Approach

**Cleaning:**
- removed 21 rows with missing or unmapped values (27,880 rows left)
- dropped `id`, `City`, `Profession`, `Degree`, `Job Satisfaction` and `Work Pressure`

**Encoding:**
- gender and yes/no fields encoded as binary
- sleep duration and dietary habits encoded as ordered values

**Split and scaling:** 80/20 stratified train/test split, with `StandardScaler`.

**Models:** Logistic Regression, Decision Tree, and Random Forest.

## Results

| Model | Accuracy | ROC-AUC | Precision | Recall | F1 |
|---|---|---|---|---|---|
| **Logistic Regression** | **85.11%** | **0.924** | 0.86 | 0.89 | 0.87 |
| Random Forest | 83.70% | 0.914 | 0.85 | 0.88 | 0.86 |
| Decision Tree | 82.80% | 0.872 | 0.84 | 0.87 | 0.86 |

The strongest predictors, by Random Forest feature importance, are suicidal thoughts (23.4%), academic pressure (16.6%) and CGPA (12.5%).

## Files

| Path | Description |
|---|---|
| [`notebook/Depression_Prediction.ipynb`](notebook/Depression_Prediction.ipynb) | Full pipeline: EDA, preprocessing, training, evaluation |
| [`report/Student_Depression_Prediction_Report.pdf`](report/Student_Depression_Prediction_Report.pdf) | Final project report |
| [`presentation/Student_Depression_Prediction_Slides.pdf`](presentation/Student_Depression_Prediction_Slides.pdf) | Presentation slides |
| [`data/Student Depression Dataset.xlsx`](data) | Dataset |

## Running

The notebook was written for Google Colab. Upload the dataset, or change the path in the `pd.read_excel(...)` cell, then run all cells.
