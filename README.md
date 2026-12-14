# ClinVar Variant Classification with Leakage Controls & Gene-Prior Ablation

## Problem Statement

Clinical variant interpretation is challenging due to conflicting annotations and heterogeneous feature types.

This project builds and compares machine learning models to predict whether ClinVar variants have conflicting or consistent clinical interpretations using curated genomic annotations and a character-level TF-IDF text baseline.

## Dataset

- Source: https://www.kaggle.com/datasets/kevinarvai/clinvar-conflicting
- Dataset documentation: https://github.com/arvkevi/clinvar-kaggle
- Dataset size after preprocessing: 65,188 records.

**Target variable (`CLASS`):**
- 0: Consistent clinical classifications.
- 1: Conflicting clinical classifications.

## Clinical Significance

- Conflicting clinical interpretations of genetic variants can introduce uncertainty in diagnosis and clinical decision-making. Identifying variants likely to have conflicting classifications may help prioritise cases for further expert review.
- This project investigates potential gene-level shortcut learning through the removal of `SYMBOL`, examining whether model performance relies on gene-specific priors rather than generalisable variant-level information.

## Leakage Prevention

- Dropped fields containing potentially revealing clinical interpretations or clinical annotation metadata (e.g., `CLNSIG*`, `CLNDN*`, `CLNREVSTAT`).
- Removed additional text columns containing potential label-related tokens (e.g., "pathogenic", "benign", "uncertain significance") when they appeared at non-trivial rates.
- Fit preprocessing statistics on the training split only, including median imputation, robust scaling and categorical mode imputation.
- Aligned one-hot encoded test features with the training feature columns.
- Fit TF-IDF on training text only and applied it to the test set using `.transform()`.
- Token-based leakage scanning was performed globally. A stricter implementation would scan the training set only and apply the resulting column exclusions to both splits.

## Approach

### Representation A — Curated Genomic Features

**Numerical features:**
- `CADD_PHRED`
- `CADD_RAW`
- `LoFtool`
- `BLOSUM62`
- Population allele frequencies

**Categorical features:**
- `Consequence`
- `IMPACT`
- `SYMBOL`

**Preprocessing:**
- Median imputation
- Robust scaling
- Categorical mode imputation
- One-hot encoding

**Models:**
- Random Forest (primary model, 150 trees)
- Logistic Regression (baseline)

Balanced class weights were used to address class imbalance.

### Representation B — Text Baseline

- Character-level TF-IDF (2–4 grams).
- Text constructed from `REF`, `ALT`, `Codons`, `Amino_acids`, `Consequence` and `IMPACT`.
- Maximum vocabulary size: 5,000 features.
- Logistic Regression classifier.

## Ablation Study

Evaluated the effect of removing the `SYMBOL` (gene name) feature to investigate model dependence on gene-level priors.

### Gene-Level Shortcut Learning

- Removing `SYMBOL` resulted in a measurable performance decline, suggesting that gene identity contributes predictive information beyond the remaining variant-level annotations.
- Gene-specific patterns may reflect biological characteristics, historical research coverage or differences in clinical annotation practices.
- Although gene identity can provide legitimate predictive information, excessive reliance on it may inflate benchmark performance when the same genes appear in both training and test sets.
- This ablation demonstrates dependence on gene identity but does not conclusively establish shortcut learning or generalisation to unseen genes. Gene-disjoint validation is required to investigate this further.

## Key Results

### Model Performance (Test Set)

| Model | ROC-AUC | Average Precision | Balanced Accuracy | F1 | Accuracy |
|---|---:|---:|---:|---:|---:|
| RF (curated) | 0.775 | 0.496 | 0.638 | 0.451 | 0.764 |
| LR (curated) | 0.726 | 0.433 | 0.671 | 0.507 | 0.633 |
| LR (text) | 0.568 | 0.297 | 0.542 | 0.384 | 0.508 |

Random Forest achieved the strongest ranking performance based on ROC-AUC and Average Precision. However, Logistic Regression with curated features achieved higher balanced accuracy and F1 at the fixed decision threshold of 0.5.

The curated genomic representations outperformed the character-level text baseline in this experimental setup.

### Ablation (Random Forest)

| Model | ROC-AUC | Average Precision | Balanced Accuracy | F1 | Accuracy |
|---|---:|---:|---:|---:|---:|
| RF (with SYMBOL) | 0.775 | 0.496 | 0.638 | 0.451 | 0.764 |
| RF (without SYMBOL) | 0.735 | 0.443 | 0.594 | 0.365 | 0.744 |

Removing `SYMBOL` reduced ROC-AUC by 0.040 and Average Precision by 0.053, suggesting reliance on gene-level information.

## Visuals

Saved in the `results/` folder:

- Confusion matrix (Random Forest, threshold = 0.5)
- ROC curves (all models)
- Precision-Recall curves
- Top-15 Random Forest feature importances

## Limitations

- Results are based on a single stratified train/test split, so performance may vary across different splits.
- The random variant-level split does not directly evaluate generalisation to unseen genes.
- Removing `SYMBOL` does not eliminate all gene-level information, as other annotations such as `LoFtool` may also contain gene-specific information.
- Token-based leakage scanning was performed before the train/test split.
- No systematic hyperparameter tuning or decision threshold optimisation was performed.
- Impurity-based feature importance measures model reliance rather than causal relationships.
- The model predicts classification disagreement, not the underlying pathogenicity of genetic variants.

## How to Run

1. Install dependencies: `pip install -r requirements.txt`
2. Download `clinvar_conflicting.csv` from Kaggle and place it in the project root.
3. Run the notebook: `jupyter notebook clinvar_variant_classification.ipynb`

## Future Work

- Evaluate generalisation using gene-disjoint train/test splits or grouped cross-validation.
- Perform leakage screening exclusively on the training set.
- Optimise decision thresholds based on precision-recall trade-offs rather than using a fixed threshold of 0.5.
- Investigate probability calibration and uncertainty-aware prediction.
- Explore permutation importance for more robust feature interpretation.
- Validate the model on a held-out ClinVar release or an independent variant dataset to assess robustness.
