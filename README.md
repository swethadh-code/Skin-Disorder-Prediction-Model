# Skin-Disorder-Prediction-Model
# Skin Disorder Type Prediction

Predicts one of six skin disorders from a patient's clinical and biopsy findings.

## Objectives
1. Analyse the skin disorder data.
2. Build a model to predict the disease class.
3. Compare models and suggest the best one for production.
4. Suggest how doctors can identify the disease early.

## Dataset
Dermatology dataset, UCI Machine Learning Repository.

- 366 patients, 34 features and 1 target (`class`)
- Features are mostly severity scores from 0 to 3; `family_history` is 0 or 1; `Age` is in years
- 8 missing `Age` values (marked `?`), no duplicate rows

| Class | Disorder | Patients |
|---|---|---|
| 1 | Psoriasis | 112 |
| 2 | Seborrheic dermatitis | 61 |
| 3 | Lichen planus | 72 |
| 4 | Pityriasis rosea | 49 |
| 5 | Chronic dermatitis | 52 |
| 6 | Pityriasis rubra pilaris | 20 |

## Method
- Exploratory data analysis
- Stratified 80:20 train-test split
- sklearn pipelines: median imputation, scaling where needed, model
- Logistic Regression, KNN, SVM, Random Forest and Multinomial Naive Bayes
- Tuning with `RandomizedSearchCV` (5-fold, macro F1)
- Nested cross-validation, feature engineering test, error analysis, permutation importance and probability calibration

## Results
Selected model: **Tuned Multinomial Naive Bayes** (`alpha=0.05`, `fit_prior=True`), chosen by cross-validation.

| Measure | Score |
|---|---|
| CV macro F1 | 0.981 |
| Nested CV macro F1 | 0.978 |
| Test accuracy | 95.9% |
| Test macro recall | 0.958 |
| Test macro F1 | 0.955 |

SVM and tuned Random Forest had higher test accuracy (97.3%). All test errors of the selected model were seborrheic dermatitis predicted as pityriasis rosea.

## How to run
1. Install the libraries: pip install pandas numpy matplotlib seaborn scikit-learn notebook
2. Put `dataset_35_dermatology (1).csv` in the same folder as the notebook.
3. Open `skin_disorder_pred.ipynb` and run all cells.

## Limitations
- Small dataset from one source, with no external validation.
- Test results were viewed during development.
- For decision support only; a doctor makes the diagnosis.