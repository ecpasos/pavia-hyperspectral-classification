# Hyperspectral Land Cover Classification (Pavia University)

Compares three neural networks for classifying land cover in the Pavia University hyperspectral scene: an MLP, a 2D-CNN, and a 3D-CNN with spectral and spatial attention (SS-A3D).

Final project for EE 258 (Neural Networks), San José State University, Fall 2025. By Eugenio Pasos.

![One spectral band and a pseudo-RGB view of the Pavia University scene](figures/scene.png)

## Results

Trained on 5% of the labeled pixels, validated on 5%, and tested on the remaining 90%.

| Model | Parameters | Test accuracy | Cohen's kappa |
| :-- | --: | --: | --: |
| MLP | 1,992,713 | 96.6% | 0.955 |
| **2D-CNN** | **37,033** | **99.8%** | **0.997** |
| SS-A3D (3D-CNN with attention) | 89,566 | 99.6% | 0.995 |

Both CNNs clearly beat the MLP. The 2D-CNN is the best choice here: it matches the attention model with less than half the parameters.

![Validation loss per epoch for the three models](figures/validation_loss.png)

## Method

1. Split the labeled pixels by class (stratified 5/5/90).
2. Reduce 103 spectral bands to 30 with PCA, fitted on the training pixels only.
3. Cut an 11×11 patch around each labeled pixel.
4. Train each model for up to 100 epochs with class weights, label smoothing, and early stopping.

Training and test pixels come from the same image, so neighboring patches can overlap. Expect lower accuracy on a new scene.

## Run it

`classification.ipynb` downloads the dataset by itself and was run on a Google Colab T4 GPU. To run locally:

```bash
pip install -r requirements.txt
jupyter notebook
```

`data_exploration.ipynb` needs `PaviaU.mat` and `PaviaU_gt.mat` in this folder. Both are available from this [Hugging Face mirror](https://huggingface.co/datasets/danaroth/pavia).

## Files

| File | Contents |
| :-- | :-- |
| `classification.ipynb` | Preprocessing, the three models, and evaluation |
| `data_exploration.ipynb` | Band statistics, PCA view, outlier checks, and class spectra |
| `docs/report.pdf` | Original course report (its results are from an earlier version of the notebook) |

ChatGPT and Gemini were used to help write the code and report.
