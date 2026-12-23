# AI for Medicine

My notes and code on machine learning for medicine: diagnosis, prognosis, treatment and interpretation, with a focus on medical images. Most of it is written from scratch in NumPy. I do not use scikit-learn or survival-analysis libraries.

I finished the DeepLearning.AI *AI for Medicine* specialization. This repository is my own write-up of those topics, with new code and new data. It does not contain the course assignments, their data or their solutions.

**Author:** Ibeh Pauline Chioma

## What's inside

**01 Diagnosis**
- [Evaluating a diagnostic model](01-diagnosis/01_evaluating_diagnostic_models.ipynb): sensitivity, specificity, PPV, ROC, precision-recall, bootstrap intervals, calibration
- [Class imbalance and patient leakage](01-diagnosis/02_class_imbalance_and_patient_leakage.ipynb): weighted loss, and why splits must be made by patient
- [3D MRI preprocessing and segmentation losses](01-diagnosis/03_mri_preprocessing_and_segmentation_losses.ipynb): patches, soft Dice with its gradient, HD95

**02 Prognosis**
- [Linear risk score and C-index](02-prognosis/01_linear_risk_score_and_cindex.ipynb)
- [Trees, forests and missing data](02-prognosis/02_trees_forests_and_missing_data.ipynb)
- [Kaplan-Meier and the log-rank test](02-prognosis/03_survival_kaplan_meier_logrank.ipynb)
- [Cox model and survival forest](02-prognosis/04_cox_model_and_survival_forest.ipynb)

**03 Treatment and interpretation**
- [Estimating treatment effects](03-treatment-and-interpretation/01_estimating_treatment_effects.ipynb): S-learner, T-learner, C-for-benefit
- [Extracting labels from reports](03-treatment-and-interpretation/02_extracting_labels_from_reports.ipynb): rules for negation and uncertainty
- [Model interpretation](03-treatment-and-interpretation/03_model_interpretation.ipynb): permutation importance, Shapley values, occlusion

**04 Additional topics**
- [Image registration](04-additional-topics/01_image_registration.ipynb): mean squared error against mutual information
- [Reliability](04-additional-topics/02_reliability_subgroups_shift_uncertainty.ipynb): subgroups, scanner shift, uncertainty

**05 Kaggle projects** (PyTorch, real images)
- [Chest X-ray classification with DenseNet121](05-kaggle-projects/01_chest_xray_multilabel_densenet_kaggle.ipynb)
- [Brain tumour segmentation with a 3D U-Net](05-kaggle-projects/02_brain_tumour_segmentation_3d_unet_kaggle.ipynb)

## Running it

```bash
git clone https://github.com/paulineibehchioma-boop/ai-for-medicine.git
cd ai-for-medicine
pip install -r requirements.txt
jupyter lab
```

Folders 01 to 04 run on an ordinary laptop with no downloads, and are saved with their outputs. Folder 05 needs a GPU and the datasets, so it runs on Kaggle (see [its README](05-kaggle-projects/README.md)).

## Notes on honesty

- The data in folders 01 to 04 are simulated, so that I know the right answer. They say nothing about real patients.
- This is learning code. It is not a medical device and must not be used for clinical decisions.

## How this was made

I put this repository together with help from an AI assistant (Claude) for structuring the notebooks and writing the code and notes, based on my coursework.

## Licence

MIT, see [LICENSE](LICENSE).
