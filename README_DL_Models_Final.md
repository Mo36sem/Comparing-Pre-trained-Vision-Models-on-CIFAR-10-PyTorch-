# Comparing Pre-trained Vision Models on CIFAR-10 (PyTorch)

This project compares the performance of multiple pre-trained convolutional neural networks (CNNs) on the CIFAR-10 dataset using PyTorch. The goal is to fine-tune pre-trained models from `torchvision.models` and evaluate their classification accuracy.

## 🎯 Objective

- Fine-tune pre-trained CNN models on a vision dataset (e.g., CIFAR-10).
- Compare test accuracy across different models.
- Use consistent training settings to ensure fair comparison.

## 🧠 Models Used

The following models were trained and evaluated:
- ResNet18
- DenseNet121
- VGG16

Each model was modified to match the number of output classes in the CIFAR-10 dataset.

## 📦 Dataset

- **Dataset**: CIFAR-10 (10 classes, 60,000 images)
- **Preprocessing**:
  - Resized images to 224x224
  - Normalized pixel values
  - Converted to tensors using `torchvision.transforms`

## ⚙️ Training Settings

- **Loss Function**: CrossEntropyLoss
- **Optimizer**: Adam
- **Learning Rate**: 0.001
- **Batch Size**: 32
- **Epochs**: 5
- **Device**: GPU (if available)

## 📊 Results Summary

| Model       | Test Accuracy (%) |
|-------------|-------------------|
| ResNet18    | 88.97%            |
| DenseNet121 | 10.82%            |
| VGG16       | 9.13%             |

## 🚀 How to Run

1. Install dependencies (`torch`, `torchvision`, `tqdm`, etc.)
2. Run the Jupyter Notebook on Google Colab or locally with GPU support.
3. Modify `num_classes` as needed for different datasets.

## 📁 Files

- `vision_models_comparison.ipynb`: Contains all training and evaluation code.
- `README.md`: Project description and summary.

## 🧠 Notes

- Be sure to use `model.to(device)` and `torch.cuda.is_available()` for efficient training.
- Progress bars can be added using `tqdm` for better visibility.
- The last classification layer is customized per dataset.

## 🔗 References

- [torchvision.models documentation](https://pytorch.org/vision/stable/models.html)
- [CIFAR-10 Dataset](https://www.cs.toronto.edu/~kriz/cifar.html)
