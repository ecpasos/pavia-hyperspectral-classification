# Hyperspectral Land Cover Classification (Pavia University)

Compares three neural networks for classifying land cover in the Pavia University hyperspectral scene: an MLP, a 2D-CNN, and a 3D-CNN with spectral and spatial attention (SS-A3D).

Final project for EE 258 (Neural Networks), San José State University, Fall 2025. By Eugenio Pasos.

![One spectral band and a pseudo-RGB view of the Pavia University scene](figures/scene.png)

## Results

Trained for 5 epochs on 5% of the labeled pixels, validated on 5%, tested on the remaining 90%.

| Model | Parameters | Test accuracy | Cohen's kappa |
| :-- | --: | --: | --: |
| MLP | 1,992,713 | 95.1% | 0.936 |
| **2D-CNN** | **37,033** | **98.4%** | **0.979** |
| SS-A3D (3D-CNN with attention) | 89,566 | 47.1% | 0.347 |

The simple 2D-CNN won with the fewest parameters. The attention model, which I expected to do best, did much worse.

![Validation loss per epoch for the three models](figures/validation_loss.png)

## Method

1. Reduce 103 spectral bands to 30 with PCA.
2. Cut an 11×11 patch around each labeled pixel.
3. Split the patches by class (stratified 5/5/90).
4. Train each model with class weights and label smoothing.

## Limitations

- **Short training.** SS-A3D's validation loss was still falling at epoch 5, so its score reflects an undertrained model, not the limit of the architecture.
- **Optimistic test scores.** Training and test pixels are drawn at random from one image, so their patches overlap. A split by region would be a stricter test.
- **PCA uses the whole image.** The notebook fits PCA on all pixels, including test pixels. The report says it was fitted on training pixels only; the notebook is what was actually run.

## Run it

`classification.ipynb` downloads the dataset by itself and was run on a Google Colab T4 GPU. To run locally:

```bash
pip install -r requirements.txt
jupyter notebook
```

`data_exploration.ipynb` needs `PaviaU.mat` and `PaviaU_gt.mat` in this folder. Both are on the [Hyperspectral Remote Sensing Scenes](http://www.ehu.eus/ccwintco/index.php/Hyperspectral_Remote_Sensing_Scenes) page.

## Files

| File | Contents |
| :-- | :-- |
| `classification.ipynb` | Preprocessing, the three models, and evaluation |
| `data_exploration.ipynb` | Band statistics, PCA view, outlier checks, and class spectra |
| `docs/report.pdf` | Full project report |

ChatGPT and Gemini were used to help write the code and report.
