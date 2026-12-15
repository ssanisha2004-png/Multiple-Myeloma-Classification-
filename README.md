# Plasma-cell classification and exploratory myeloma screening with a Modified FasterNet-T1 and BCGRA

Code and result files for the manuscript **"A Modified FasterNet-T1 with BCGRA-Based Framework for Plasma Cell Analysis and Multiple Myeloma Classification"** (IJIES, Paper ID 20266765).

The pipeline classifies expert-annotated bone-marrow cells as plasma or non-plasma, then turns the cell-level predictions into an **exploratory** patient-level screening result: a patient is called Myeloma when at least 10% of their cells are predicted as plasma cells. This is a screening indicator on annotated crops. It is not a diagnosis and it is not an automatic detection pipeline.

## What the code does

1. Reads the expert YOLO-format boxes of the PCMMD dataset and crops every annotated cell (2,026 cells from 10 patients: 459 plasma, 1,567 non-plasma). No detector is trained or run.
2. Per-patient Reinhard (Lab) colour normalisation. In the patient-grouped protocol the target is computed from the development patients of each fold only.
3. **Part A (supplementary):** image-grouped 5-fold cross-validation. Patients are shared between training and test, so these cell-level numbers are optimistic.
4. **Part B (main result):** patient-grouped 5-fold cross-validation. Each fold tests one Myeloma and one normal patient with a model that never saw them. One Myeloma and one normal patient form the validation set (early stopping, checkpoint and cell threshold). The other six patients train.
5. Cell threshold: searched on the validation patients only, on a grid from 0.01 to 0.99, maximising the plasma-class F1. The model outputs P(non-plasma); a cell is non-plasma if P is at or above the threshold.
6. Patient level: percentage of cells predicted as plasma, 10% cut-off, image-cluster bootstrap (2,000 resamples), cut-off sensitivity and an exact binomial confidence interval.
7. Model: FasterNet-style backbone (channels 64-128-256-512, depths 2-2-4-2, partial convolution with n_div = 4, 3 × 3) with the two-way BCGRA gate (reduction ratio r = 4), about 4.775 M parameters.

## Repository content

| File | Purpose |
|---|---|
| `Myeloma_final.ipynb` | Full pipeline: crops, normalisation, Part A, Part B, patient-level analysis and figures |
| `se_cbam_full.ipynb` | SE and CBAM variants of the ablation (r = 4), trained on the same folds and seeds |
| `sensitivity_robustness.py` | Missed / duplicated-cell sensitivity (Table 12) and stain / acquisition robustness (Table 15) from the saved predictions; no retraining |
| `requirements.txt` | Python packages and versions (**add**) |
| `environment.json` | Python, TensorFlow, Keras, library versions and GPU written by the notebook (**add**) |
| `results/` | Output files listed below (**add**) |
| `baselines/` | Notebook for ResNet-50, DenseNet-121 and MobileNetV3-Small on the same splits (**add**) |

## Data

The images are **not** included. Download the PCMMD dataset from its publication and data repository:

C. L. B. Andrade, M. V. Ferreira, B. M. Alencar, et al., "PCMMD: A novel dataset of plasma cells to support the diagnosis of multiple myeloma," *Scientific Data*, vol. 12, Art. no. 161, 2025, doi: 10.1038/s41597-025-04459-1.

The notebook expects the zip of the data repository at `ZIP_PATH` and the folder `.../data/detection/patients/` with one folder per patient (`images/` and `labels/`). Patients 01 to 05 are Myeloma and 06 to 10 are normal (reference diagnoses of the dataset).

The annotation files used here give 2,026 cells (459 plasma). The dataset publication reports 2,021 cells (454 plasma). The non-plasma counts agree for every patient and the five extra plasma annotations are in patients 02 (+2), 03 (+1) and 04 (+2). They were kept, and `results/crop_table_raw.csv` maps every crop to its source image, patient, class and box.

## Setup

- Developed and run in Google Colab with a GPU; TensorFlow / Keras. Exact versions: see `environment.json` and `requirements.txt`.
- Edit the path block at the top of the notebook (`ZIP_PATH`, `EXTRACT_PATH`, `DATASET_ROOT`, `OUT_DIR`) to match your Drive or local folders.
- `QUICK_TEST` must be `False`. If it is `True`, every model trains for only 2 epochs and the results are not valid.

```bash
pip install -r requirements.txt
```

## How to reproduce

1. Open `Myeloma_final.ipynb` and run the cells from the top: configuration, crops, normalisation, data pipeline, models, training functions.
2. **Part A** (image-grouped CV, optional): run the Part A cell.
3. **Part B** (main result): run the cross-validation engine and the Part B cell (`run_cv([MAIN_VARIANT])`). It is resumable: finished folds are skipped after a disconnect. Delete the `cv/<variant>/` folder to force retraining.
4. Run the patient-level cells (patient table, bootstrap, cut-off sensitivity) and the figure cells.
5. **Ablation variants:** after Part B, run `run_cv(ABLATION_VARIANTS)` (ungated, A-to-B, B-to-A, self-gate, original T1 depths 1-2-8-2). They use the same folds, seeds and training settings.
6. **SE and CBAM:** run `se_cbam_full.ipynb` (also with `QUICK_TEST = False`).
7. **Sensitivity and robustness:**

```bash
python sensitivity_robustness.py --preds results/main_cell_predictions_all.csv --out results/analysis_outputs
```

Training settings: AdamW (learning rate 3e-4, weight decay 1e-4), batch size 16, label smoothing 0.05, balanced class weights, up to 30 epochs, early stopping on validation ROC-AUC (patience 6, best-epoch weights restored), learning rate halved after 3 epochs without validation-loss improvement, Glorot-uniform initialisation, seed 42. The seed of each patient-grouped fold model is 42 + 100 × fold + 1 and of each image-grouped model is 42 + fold.

## Output files (`OUT_DIR`)

| File or folder | Content |
|---|---|
| `crop_table_raw.csv`, `skipped_labels.csv`, `image_label_file_check.csv`, `duplicate_boxes.csv`, `reconciliation_with_PCMMD_table1.csv` | Crop table with box coordinates, label lines that were skipped, per-patient image and label checks, near-duplicate boxes, comparison with the published per-patient counts |
| `fold_composition.csv` | Patients and plasma / non-plasma counts of every training, validation and test split |
| `cv/two_way/r0_f1_pred.csv` to `r0_f5_pred.csv` | Out-of-fold cell predictions of the proposed model: P(non-plasma), fold threshold, predicted class, and predictions under 8 stain / acquisition changes |
| `cv/<variant>/` | Same files for each ablation variant, plus `_meta.json` (threshold, selected epoch, seeds, patient lists), `_history.csv` and `complexity.csv` (parameters, FLOPs, latency) |
| `main_cell_predictions_all.csv` | All 2,026 pooled out-of-fold cell predictions |
| `patient_table_all_repeats.csv`, `patient_screening_summary.csv`, `patient_stability_across_repeats.csv` | Per-patient counts, predicted percentage, screening class and summary |
| `patient_pct_bootstrap_repeat0.csv`, `patient_cutoff_sensitivity.csv`, `within_patient_diagnostic.csv` | Bootstrap intervals, cut-off sensitivity, within-patient ranking quality |
| `partA_*` | Image-grouped fold predictions, histories and metrics |
| `hsv_raw.csv`, `hsv_normalized.csv` | Colour (HSV) diagnostic before and after normalisation |
| `checkpoints/` | Best-epoch weights of every model (large; **do not commit**, see below) |
| `figures/` | Figures at 300 dpi |

## Mapping to the manuscript

| Manuscript | Produced by |
|---|---|
| Table 1 (fold composition) | `fold_composition.csv` |
| Table 2 (settings) | Configuration cell of `Myeloma_final.ipynb` |
| Tables 3 and 4, Figs 6 to 9 (image-grouped) | `partA_*` files |
| Table 5, Figs 10 (patient-grouped cells) | `main_cell_predictions_all.csv` |
| Tables 6 to 8, Figs 11 and 12 (patient level) | `patient_table_all_repeats.csv`, `patient_screening_summary.csv` |
| Bootstrap and cut-off sensitivity | `patient_pct_bootstrap_repeat0.csv`, `patient_cutoff_sensitivity.csv` |
| Tables 9 and 10 (ablation, cost) | `cv/<variant>/r0_f*_pred.csv`, `complexity.csv` |
| Table 11 (baselines) | `baselines/` (**add**) |
| Table 12 (missed / duplicated cells) | `sensitivity_robustness.py` -> `sens_min_flip.csv`, `sens_scenarios.csv`, `sens_summary.csv` |
| Table 15 (stain / acquisition) | `sensitivity_robustness.py` -> `robustness.csv` |

Update the table numbers if they change in the final manuscript.

## Reproducibility notes

- Everything reported is from **one run, one patient partition and seed 42**. Deterministic GPU operations are not enforced (`DETERMINISTIC_OPS = False`), so a rerun with the same seed can differ slightly.
- The cell threshold is chosen per fold on two validation patients only, so it varies widely between folds (0.09 to 0.78).
- Ten patients cannot support a population-level accuracy estimate. The exact 95% confidence interval for 9 of 10 correct patients is 55.5% to 99.7%.
- Model weights are large. Do not commit `checkpoints/`; put them in a GitHub Release or Zenodo and link them here.

## Citation

If you use this code, please cite the manuscript (reference to be added after publication) and the PCMMD dataset paper above.

## Licence

Add a licence file (for example MIT or Apache-2.0). The PCMMD data has its own licence; check the terms of the dataset repository before redistributing any images.

## Contact

Anisha S S and co-authors. Repository: `https://github.com/<user>/<repo>`
