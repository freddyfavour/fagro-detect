# Fagro-detect

**Crop Leaf Health Classifier using Quantum Machine Learning**
HeGUTTS Fellowship Capstone Project

---

## Overview

**Fagro-detect** is a quantum-inspired machine learning project designed to classify crop leaves as **healthy** or **diseased** based on leaf characteristics. The system leverages Qiskit’s quantum circuits to explore quantum feature mapping and classification, demonstrating a hands-on approach to integrating quantum computing with agricultural AI.

---

## Features

* Classifies leaf health using a dataset of leaf attributes:

  * **Green intensity**
  * **Moisture**
  * **Texture**
  * **Spot coverage**
* Quantum-based classifier using Qiskit Machine Learning (VQC)
* Simple visualization of dataset features using Matplotlib
* Lightweight and beginner-friendly setup with minimal quantum repetitions and optimizer iterations

---

## Dataset

The sample dataset consists of 8 observations (4 healthy, 4 diseased), with features:

| Feature  | Description                     |
| -------- | ------------------------------- |
| Green    | Leaf greenness (0–1)            |
| Moisture | Leaf moisture content (0–1)     |
| Texture  | Surface roughness (0–1)         |
| Spots    | Presence of disease spots (0–1) |

Labels:

* 0 = Healthy
* 1 = Diseased

---

## Installation

1. Clone the repository:

```bash
git clone https://github.com/freddyfavour/fagro-detect.git
cd fagro-detect
```

2. Install dependencies:

```bash
pip install numpy matplotlib qiskit qiskit-machine-learning
```

3. Launch Jupyter Notebook:

```bash
jupyter notebook
```

---

## Usage

1. Open `Fagro-detect.ipynb` in Jupyter Notebook.
2. Run the cells in order:

   * Load packages and set random seed
   * Prepare dataset
   * Visualize leaf data
   * Train the quantum classifier (VQC)
3. Check predictions and accuracy.

---

## Example

```python
# Sample dataset visualization
plt.scatter(X[:,0], X[:,1], c=y)
plt.xlabel("Green Intensity")
plt.ylabel("Moisture")
plt.show()
```

---

## Notes

* Focused on demonstrating **quantum ML concepts** rather than production-level performance.

---

## Future Work

* Expand dataset to include more crops and diverse conditions
* Explore different quantum feature maps and variational circuits
* Integrate with a real-time leaf image processing pipeline

---

## License

MIT License
