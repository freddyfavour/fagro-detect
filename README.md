# FagroDetect: Tomato Leaf Disease Classifier (Healthy vs Diseased)

A simple, lightweight machine learning project that classifies tomato leaf images as **Healthy** or **Diseased** (any of the 9 common tomato diseases) using hand-crafted image features and a Quantum Variational Classifier (VQC) from Qiskit.

This is an educational/proof-of-concept project exploring quantum machine learning on a real-world agricultural problem.

## 🌿 Problem
Early detection of tomato leaf diseases (bacterial spot, early/late blight, leaf mold, etc.) is crucial for farmers. This project uses classical image processing to extract meaningful features and trains a small quantum classifier to distinguish healthy leaves from diseased ones.

## 📊 Dataset
The project uses the publicly available **[New Plant Diseases Dataset (Augmented)](https://www.kaggle.com/datasets/vipoooool/new-plant-diseases-dataset)** from Kaggle.

- `train/` folder: Augmented training images
- `valid/` folder: Original validation images
- Classes:
  - `Tomato___healthy`
  - 9 diseased classes (Bacterial spot, Early blight, Late blight, Leaf Mold, Septoria leaf spot, Spider mites, Target Spot, Yellow Leaf Curl Virus, Mosaic virus)

## 🛠️ Features (Hand-crafted – no deep learning)
6–8 carefully chosen features based on plant pathology research:
- Green channel mean
- Red channel mean
- Excess Green Index (ExG)
- Red/Green ratio
- HSV saturation (masked on leaf area)
- Texture standard deviation
- Laplacian spots (edge sharpness)
- Sobel edge contrast

These features capture:
- Chlorophyll loss (yellowing/browning)
- Lesion/spot formation
- Texture irregularities
- Moisture/discoloration changes

## ⚛️ Model
- **Quantum Classifier**: Variational Quantum Classifier (VQC) using Qiskit Machine Learning
  - Feature map: `ZZFeatureMap` (reps=1–3)
  - Ansatz: `RealAmplitudes` (reps=1)
  - Optimizer: COBYLA
- **Classical Baseline**: SVM (for comparison)

## 📈 Current Results (as of Jan 2026)
| Configuration                  | Training Images | Training Acc | Validation Acc (balanced) |
|-------------------------------|-----------------|--------------|---------------------------|
| 270 images, 6 features, VQC   | 135 + 135       | ~75–85%      | ~78–88%                   |
| Classical SVM (same features) | 135 + 135       | ~82–90%      | ~85–92%                   |

> Goal: Reach 90%+ with more data and tuning.

## 🚀 How to Run

### Prerequisites
- Python 3.9+
- Jupyter Notebook or Google Colab

### Installation
```bash
pip install numpy matplotlib scipy qiskit qiskit-machine-learning qiskit-algorithms scikit-learn
```

### Dataset Setup
1. Download the dataset from [Kaggle](https://www.kaggle.com/datasets/vipoooool/new-plant-diseases-dataset)
2. Extract to project folder:
   ```
   New Plant Diseases Dataset(Augmented)/
   └── New Plant Diseases Dataset(Augmented)/
       ├── train/
       └── valid/
   ```
3. Or mount in Google Drive and adjust paths in notebook.

### Run the Notebook
Open `Model0.2.0.ipynb` (or latest) and run all cells.

Recommended settings for low-resource devices:
- Training images: 100–200 total
- `zz_feature_map(reps=1)`
- `real_amplitudes(reps=1)`
- `maxiter=100`

## 📝 Notes
- This is a **learning project** exploring quantum ML on agriculture.
- On limited hardware (4GB RAM), use reduced settings or classical SVM.
- For production-level accuracy (95%+), use transfer learning with CNNs (e.g., ResNet, EfficientNet).

## 🔮 Future Improvements
- Increase dataset size (1000+ per class)
- Add data augmentation
- Use CNN-extracted features with quantum classifier
- Multi-class classification (identify specific disease)
- Deploy as web/mobile app for farmers

## 📄 License
MIT License – feel free to use, modify, and share.

## 👤 Author
Favour Alfred – Passionate about AI for Agriculture 🌱

---
**FagroDetect** – Detecting plant diseases, one leaf at a time.

Let me know if you want to add badges (e.g., Python version, license), screenshots, or make it more professional! 🚀
```
