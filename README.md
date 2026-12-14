# Garbage Classification with Transfer Learning

Computer Vision for Developers - SDAIA Academy (instructor: Musa Ibn Rashid)

**Team:** *Faten Alshabanat* 

## Project

This project trains an image classifier that recognises the type of a piece of waste (for example plastic, paper, metal, glass, cardboard, clothes) from a photo. A model like this could sit inside a smart recycling bin or a waste-sorting app, helping people and sorting facilities separate recyclable material faster.

## Dataset

* **Source:** Kaggle - [Garbage Classification (mostafaabla)](https://www.kaggle.com/datasets/mostafaabla/garbage-classification)
* **Size:** *15,515* images in *12* classes (the notebook prints both numbers and a per-class bar chart)
* **Split:** 70% train / 15% validation / 15% test, stratified by class with a fixed seed (42). The test set is only used for the "before training" and "after training" measurements.
* A grid of sample images is saved by the notebook as `samples.png`.

The dataset is not committed to this repo. The notebook downloads it with `kagglehub`.

## Model

* Pretrained **ResNet-18** (ImageNet weights) with a new last layer for our classes (transfer learning).
* Loss: cross-entropy. Optimizer: Adam.
* Settings: 6 epochs, batch size 64, image size 224x224, learning rate 1e-3 for the new head and 1e-4 for the pretrained layers, random horizontal flip as augmentation.
* "Before training" means the model with the new, still-random last layer.

## Results

All numbers below come from running `project.ipynb`. Replace the placeholders with the output of your own run.

**Training curves** (train and validation loss and accuracy per epoch):



!\[curves](curves.png)



**Before vs after training** (same test set, same metrics, macro-averaged precision / recall / F1):

|Test set|Loss|Accuracy|Precision|Recall|F1|
|-|-|-|-|-|-|
|Before training|*2.6615*|*0.0631*|*0.0354*|*0.0812*|*0.0381*|
|After training|*0.1546*|*0.9622*|*0.9497*|*0.9527*|*0.951*|

The same table is saved by the notebook as `results.csv`.

**Confusion matrix after training:**



!\[confusion matrix](confusion\_matrix.png)



**What changed and why:** *Before training, the model scored 6.3% accuracy on the test set, close to chance (8.3%). After 6 epochs of transfer learning, accuracy rose to about 96% (macro F1 about 0.95). Validation loss stopped improving after epoch 2, which suggests mild overfitting. Plastic, white-glass and metal were the weakest classes (F1 about 0.91-0.93). Next, we would try stronger augmentation and class weights.*

## How to run

Open `project.ipynb` in Google Colab, set the runtime to GPU (Runtime -> Change runtime type -> T4 GPU), and choose **Run all**. If Kaggle asks you to log in, add `KAGGLE\\\\\\\\\\\\\\\_USERNAME` and `KAGGLE\\\\\\\\\\\\\\\_KEY` to Colab Secrets (the key icon in the left bar).

