# Deep Learning Systems Project

## Project Overview

This project uses a Convolutional Neural Network (CNN) implemented in PyTorch to classify clothing and accessory images from the Fashion-MNIST dataset.

The project includes a controlled experiment comparing two learning rates to examine how this training hyperparameter affects model performance.

## Dataset

- Dataset: Fashion-MNIST
- Source: https://github.com/zalandoresearch/fashion-mnist
- Total images: 70,000
- Training and validation images: 60,000
- Test images: 10,000
- Image dimensions: 28 × 28 pixels, grayscale
- Categories: 10 clothing and accessory classes

The dataset is publicly available and is downloaded automatically through the `torchvision` library when the notebook runs. Dataset files are not stored directly in this repository.

## Model Architecture

The CNN includes:

- Two convolutional layers with ReLU activation functions
- Max-pooling layers for reducing spatial dimensions
- Fully connected layers for classification
- An output layer with 10 classification scores

Both configurations use cross-entropy loss and the Adam optimizer.

## Experimental Design

The experiment compares two learning rates while keeping the model architecture, batch size, optimizer, training epochs, and dataset partitions consistent.

| Configuration | Learning Rate | Epochs |
|---|---|---|
| Baseline CNN | 0.001 | 5 |
| Experimental CNN | 0.0001 | 5 |

The purpose is to evaluate how changing the learning rate affects training progress and classification performance.

## Results

| Metric | Baseline CNN | Experimental CNN |
|---|---|---|
| Training Accuracy | 92.22% | 87.29% |
| Validation Accuracy | 91.07% | 86.36% |
| Test Accuracy | 90.62% | 85.84% |
| Validation Loss | 0.2443 | 0.3827 |

The baseline CNN achieved higher accuracy across training, validation, and testing. The smaller learning rate produced slower convergence during the five training epochs.

Both models had difficulty distinguishing visually similar clothing categories, particularly shirts. The experimental model also showed a small decline in validation accuracy during its final epoch.

## Repository Contents

- `deep_learning.ipynb` — Dataset preparation, CNN architecture, training, controlled experiment, evaluation, and visualizations
- `module_summary.pdf` — Deep Learning Systems Analysis Report
- `requirements.txt` — Python package dependencies
- `README.md` — Project documentation and reproduction instructions

## Running the Project

1. Open `deep_learning.ipynb` in Google Colab or another compatible Jupyter environment.
2. Install the dependencies listed in `requirements.txt`.
3. Run all notebook cells in order.
4. The Fashion-MNIST dataset will download automatically when the dataset-loading cells execute.
5. Review the training curves, model comparison, classification reports, confusion matrices, and misclassified-image examples.

A GPU is recommended for faster training but is not required.

## Limitations

The experiment evaluates only two learning rates over five training epochs. The results do not establish which learning rate would perform best with longer training or different model architectures.

Fashion-MNIST is a benchmark dataset containing standardized grayscale images and does not represent the full complexity of real-world fashion imagery. Additional evaluation would be needed before applying this model in a production environment.
