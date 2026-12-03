# Skin Cancer Image Classification with Orange

Multi-class classification of skin lesion images using **Orange Data Mining**, prepared for the *Decision Support Systems* course.

## Dataset
- Source: [ISIC Archive](https://www.isic-archive.com)
- 175 dermoscopic images across 16 lesion classes (benign and malignant)

## Workflow
Import Images → Image Embedding (Inception v3) → Logistic Regression / SVM / Neural Network → Test and Score (5-fold cross-validation) → Confusion Matrix, ROC Analysis, Predictions, t-SNE

## Results
| Model | AUC | CA | MCC |
|---|---|---|---|
| **Logistic Regression** | **0.881** | **0.491** | **0.454** |

Logistic Regression was selected as the best model: it achieved the highest AUC and MCC, and its superiority was statistically confirmed.

## Files
- `Skin Cancer.pdf`: full report
- `Skin Cancer.ows`: Orange workflow (open with Orange 3 + Image Analytics add-on)

## Note
This is a training exercise. Classes with few images or similar appearance (e.g. Benign) were harder to classify, while visually distinct classes (e.g. Vascular Spider) achieved near-perfect ROC curves.
