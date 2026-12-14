# Garbage Classification with Transfer Learning

Computer Vision for Developers - SDAIA Academy (instructor: Musa Ibn Rashid)

**Team:** _team name_ - _Member 1_, _Member 2_, _Member 3 (optional)_

## Project

This project trains an image classifier that recognises the type of a piece of waste (for example plastic, paper, metal, glass, cardboard, clothes) from a photo. A model like this could sit inside a smart recycling bin or a waste-sorting app, helping people and sorting facilities separate recyclable material faster.

## Dataset

- **Source:** Kaggle - [Garbage Classification (mostafaabla)](https://www.kaggle.com/datasets/mostafaabla/garbage-classification)
- **Size:** _N_ images in _K_ classes (the notebook prints both numbers and a per-class bar chart)
- **Split:** 70% train / 15% validation / 15% test, stratified by class with a fixed seed (42). The test set is only used for the "before training" and "after training" measurements.
- A grid of sample images is saved by the notebook as `samples.png`.

The dataset is not committed to this repo. The notebook downloads it with `kagglehub`.

## Model

- Pretrained **ResNet-18** (ImageNet weights) with a new last layer for our classes (transfer learning).
- Loss: cross-entropy. Optimizer: Adam.
- Settings: 6 epochs, batch size 64, image size 224x224, learning rate 1e-3 for the new head and 1e-4 for the pretrained layers, random horizontal flip as augmentation.
- "Before training" means the model with the new, still-random last layer.

## Results

All numbers below come from running `project.ipynb`. Replace the placeholders with the output of your own run.

**Training curves** (train and validation loss and accuracy per epoch):

![curves](curves.png)

**Before vs after training** (same test set, same metrics, macro-averaged precision / recall / F1):

| Test set | Loss | Accuracy | Precision | Recall | F1 |
| --- | --- | --- | --- | --- | --- |
| Before training | _from notebook_ | _from notebook_ | _from notebook_ | _from notebook_ | _from notebook_ |
| After training | _from notebook_ | _from notebook_ | _from notebook_ | _from notebook_ | _from notebook_ |

The same table is saved by the notebook as `results.csv`.

**Confusion matrix after training:**

![confusion matrix](confusion_matrix.png)

**What changed and why:** _write 2-3 sentences after you see your results: what the curves show, how the metrics moved, which classes get confused._

## How to run

Open `project.ipynb` in Google Colab, set the runtime to GPU (Runtime -> Change runtime type -> T4 GPU), and choose **Run all**. If Kaggle asks you to log in, add `KAGGLE_USERNAME` and `KAGGLE_KEY` to Colab Secrets (the key icon in the left bar).
