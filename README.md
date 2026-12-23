
# Breast Cancer MRI Analysis

## Project Overview

This project investigates whether estrogen receptor (ER) status in breast
cancer can be predicted using dynamic contrast-enhanced MRI (DCE-MRI).
Traditional machine learning models using previously extracted radiomic
features are compared with deep learning models trained on processed
MRI images.

## Dataset

The Duke Breast Cancer MRI dataset was obtained from The Cancer Imaging
Archive (TCIA).

https://www.cancerimagingarchive.net/collection/duke-breast-cancer-mri/

The original dataset contains 922 patients and 529 radiomic features,
along with clinical information and tumor bounding box annotations.

The final analysis included 911 patients following MRI preprocessing
and quality control.

## Workflow

| Notebook | Description |
|---|---|
| 01_Final_Exploratory.ipynb | Exploratory analysis and quality control |
| 02_MRI_Preprocessing.ipynb | Patient splitting, MRI retrieval and preprocessing |
| 03_Radiomics_Classification.ipynb | Random forest and LASSO logistic regression |
| 04_DeepLearning.ipynb | Custom CNN, ResNet50, and model comparison |

## Environment Setup

The analysis was developed in Google Colab using Python 3.13.18.
The environment.yml file specifies the required software packages.

To create the Conda environment:

```bash
conda env create -f environment.yml
conda activate breast-cancer-mri
jupyter lab
```

The Conda environment has not been independently tested outside Colab.
Local execution requires replacing Google Colab-specific imports,
file upload commands, and Google Drive paths.

## Running the Analysis

Run the notebooks in numerical order.

1. Download the clinical, annotation, and radiomic Excel files from TCIA.
2. Upload the files when prompted in notebooks 01 and 02.
3. Mount Google Drive in Colab.
4. In notebook 02, set DOWNLOAD_IMAGES = True to download and
   preprocess MRI images.
5. Run notebook 03 to train the traditional machine learning models.
6. In notebook 04, set TRAIN_MODELS = True to train the CNN and ResNet50.

The default output directory is:

`/content/drive/MyDrive/Duke_Breast_MRI`

Set DOWNLOAD_IMAGES and TRAIN_MODELS to False only when the required
processed images, saved models, and training logs already exist.

A GPU runtime is recommended for deep learning.

## Results

| Model | ROC-AUC | Balanced Accuracy |
|---|---:|---:|
| Random Forest | 0.623 | 0.537 |
| LASSO | 0.691 | 0.642 |
| Custom CNN | 0.604 | 0.580 |
| ResNet50 | 0.669 | 0.630 |

LASSO logistic regression achieved the highest observed ROC-AUC
and balanced accuracy. ResNet50 outperformed the custom CNN,
suggesting a potential benefit of transfer learning.

## Limitations

The relatively small sample size, class imbalance, variability in MRI
acquisition protocols, and use of two-dimensional tumor images may
limit model performance. Independent external validation is needed.

This project is intended for educational and research purposes and
is not intended for clinical diagnosis.

