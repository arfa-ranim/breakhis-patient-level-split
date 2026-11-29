# BreakHis: patient-level split (Phase 1)

Phase 1 of a mini-project on breast-cancer histopathology classification
(benign vs malignant) with a CNN. Course: Machine Learning & Data Mining, GLSI 3.

**Planned model (Phase 2):** VGG16 with progressive fine-tuning, trained on 100x images.

## Goal
Build a Train / Validation / Test split that avoids data leakage.
Splitting by image would put images of the same patient in several sets and
inflate the results, so the split is done **by patient**.

## Dataset
BreakHis (7,909 images, 4 magnifications). Not included in this repo.
Kaggle copy used: https://www.kaggle.com/datasets/ambarish/breakhis
Official page: https://web.inf.ufpr.br/vri/databases/breast-cancer-histopathological-database-breakhis/

## Method
- Parse label, magnification and patient ID from filenames (regex), cross-checked with folder names
- Integrity checks: readability, size, color mode, MD5 and pixel-level duplicates
- One row per patient, sorted by ID, then two-stage stratified `train_test_split`
  (stratified on benign/malignant, `random_state=42`)
- Each patient's split is propagated to all its images and all magnifications
- Automatic assertions: no shared patient between splits, no pixel-identical
  image across splits, valid labels, no missing values, paths exist

## Results (from the notebook run)
| Split | Benign patients | Malignant patients | Images |
|---|---|---|---|
| Train | 17 | 40 | 5,298 |
| Validation | 3 | 9 | 1,382 |
| Test | 4 | 8 | 1,229 |

## Findings and limitations
- 82 slide folders but 81 patient IDs: slides `DC` and `LC` of patient 14-13412
  share an ID and are pixel-identical, so they are kept in the same split.
- 125 pixel-identical pairs, all within a single patient, none across splits.
- No image excluded or resized.
- The test set has only 4 benign patients, so test metrics are uncertain.
- The validation set is less benign (about 16% of images) than Train and Test.

## Files
- `phase1_notebook.ipynb`: data preparation notebook
- `split.csv`: one row per image (`image_path`, `patient_id`, `label`, `magnification`, `split`, `slide_folder`)

## Reproduce
Attach the Kaggle dataset above, set `DATA_DIR`, and run all cells.
