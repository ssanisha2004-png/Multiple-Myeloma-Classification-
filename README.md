# Plasma Cell Classification and Multiple Myeloma Screening with FasterNet-T1 and BCGRA

Code for the manuscript *“A Modified FasterNet-T1 with BCGRA-Based Framework for Plasma Cell Analysis and Multiple Myeloma Classification”* (Anisha S S, A. Shajin Nargunam).

Expert-annotated cells are cropped from bone marrow images, classified as plasma or non-plasma, and aggregated per patient. A patient is screened as Myeloma when at least 10% of their cells are predicted as plasma cells. No automatic cell detector is used. This is exploratory research on ten patients, not a diagnostic tool.

## Notebooks

| Notebook | What it does | Manuscript |
|---|---|---|
| `Myeloma_.ipynb` | Cropping, image-grouped CV, patient-grouped CV with the proposed model, figures | Tables 1, 3–8 |
| `Ablation_42.ipynb` | Gate ablation and original FasterNet-T1 depths, seed 42 | Tables 9–11 |
| `Ablation_se_cbam_42.ipynb` | SE and CBAM, seed 42 | Tables 9–11 |
| `Ablation_seeds.ipynb` | Gate ablation with seeds 123 and 202; three-seed summary | Table 12 |
| `Abaltion_se_cbam_seeds.ipynb` | SE and CBAM with seeds 123 and 202; three-seed summary | Table 12 |
| `Baseline.ipynb` | ResNet-50, DenseNet-121, MobileNetV3-Small | Table 18 |

## Data

The notebooks use the PCMMD dataset (Andrade et al., *Scientific Data*, 2025, doi: 10.1038/s41597-025-04459-1). The data are not redistributed here.

1. Download the dataset from its original source and follow its licence.
2. Place the zip file in Google Drive as `MyDrive/MMDB-main (1).zip`. `Baseline.ipynb` expects `MyDrive/MMDB-main.zip`; keep a copy under that name or edit `ZIP_PATH`.
3. After extraction, the patient folders are expected in `MMDB-main/data/detection/patients/`, each with `images/` and `labels/`.

Labels: `0` = plasma, `1` = non-plasma. The files used here give 2,026 cells (459 plasma, 1,567 non-plasma).

## Environment

Google Colab with a GPU. The saved environment record shows Python 3.13.18, TensorFlow 2.21.0 (2.22.0 in `Ablation_seeds.ipynb`), Keras 3.15.1, NumPy 2.4.6, pandas 2.2.3, scikit-learn 1.6.1, OpenCV 4.14.0, SciPy 1.16.3 and Matplotlib 3.10.0.

## How to run

Run the cells of each notebook from top to bottom, in this order:

1. `Myeloma_.ipynb`
2. `Ablation_42.ipynb`
3. `Ablation_se_cbam_42.ipynb`
4. `Ablation_seeds.ipynb`
5. `Abaltion_se_cbam_seeds.ipynb`
6. `Baseline.ipynb` (downloads ImageNet weights)

Folds that already have saved predictions are skipped. To retrain from scratch, use a new output folder.

## Seeds and splits

- Default seed: **42**. Repeat seeds: **123** and **202**.
- Part A: five-fold CV grouped by slide image.
- Part B: five-fold CV grouped by patient. Each fold has 2 test, 2 validation and 6 training patients.
- The cell threshold is chosen on each fold’s validation patients only.

GPU operations are not fully deterministic, so retrained results may differ slightly.

## Outputs

| Seed | Folder in Google Drive |
|---|---|
| 42 | `MyDrive/myeloma_full_revised/` |
| 123 | `MyDrive/myeloma_seed123/` |
| 202 | `MyDrive/myeloma_seed202/` |

| File | Contents |
|---|---|
| `crop_table_raw.csv` | Crop identifiers, patient, label and box coordinates |
| `fold_composition.csv` | Patients and cell counts in every split |
| `cv/<variant>/r0_f<fold>_pred.csv` | Out-of-fold cell predictions |
| `main_cell_predictions_all.csv` | All 2,026 predictions of the proposed model |
| `checkpoints/*.weights.h5` | Model weights |

In the prediction files, `p_nonplasma` is the probability of **non-plasma**. A cell is predicted non-plasma when `p_nonplasma >= threshold`, and plasma otherwise.

## Checkpoints

The seed 42 checkpoints of the proposed model (five folds) are available in the [v1 release](https://github.com/ssanisha2004-png/Multiple-Myeloma-Classification-/releases/tag/v1).

Download `checkpoints.zip` (about 261 MB). It contains the five `.weights.h5` files in a `checkpoints/` folder.

## Loading a checkpoint

After unzipping, build the model with `build_model(VARIANTS["two_way"])`, then load the matching file, for example `two_way_r0_f1_m1.weights.h5`. The name must end in `.weights.h5`.
