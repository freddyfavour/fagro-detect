# **Fagro-Detect**

### **A Variational Quantum Classifier for Early Crop Disease Detection in Africa**

## **1. Overview**

Fagro-Detect is a lightweight quantum machine learning project that applies a Variational Quantum Classifier (VQC) to distinguish healthy crop leaves from diseased ones using a small, feature-based dataset.
The goal is to demonstrate how quantum models, particularly variational circuits, can support agricultural diagnostics in low-data environments common across Africa.

This project was developed as part of the **AQC x Ennovate Lab 2025 Quantum Fellowship** under the *Quantum Machine Learning Implementation* track.

---

## **2. Motivation**

Agriculture feeds millions of households in Africa, yet early crop disease detection remains a persistent challenge. Most existing detection systems depend on:

* large image datasets
* heavy deep learning pipelines
* expensive imaging hardware

These requirements limit adoption by smallholder farmers.

Quantum machine learning offers promising advantages in situations where:

* data is very small
* correlations are subtle
* rapid inference is necessary
* classical models overfit easily

Variational quantum models are especially expressive for small datasets, making them ideal for this type of exploration.

---

## **3. Dataset Description**

Each sample in the dataset represents a leaf described by **four numerical features**, all normalized between 0 and 1 for quantum circuit compatibility.

### **Feature Definitions**

| Feature               | Meaning                     | Why it matters                       |
| --------------------- | --------------------------- | ------------------------------------ |
| **Green Intensity**   | How green the leaf appears  | Diseased leaves lose chlorophyll     |
| **Moisture Level**    | Water content               | Infections reduce moisture retention |
| **Texture Roughness** | Surface quality             | Diseases create bumps or lesions     |
| **Spot Density**      | Number of dark/fungal spots | A common symptom of infection        |

### **Healthy Samples**

```
[0.85, 0.70, 0.10, 0.05]
[0.80, 0.68, 0.12, 0.04]
[0.78, 0.65, 0.15, 0.03]
[0.82, 0.72, 0.11, 0.02]
```

### **Diseased Samples**

```
[0.40, 0.50, 0.45, 0.60]
[0.35, 0.48, 0.50, 0.55]
[0.38, 0.52, 0.47, 0.62]
[0.42, 0.49, 0.53, 0.58]
```

These synthetic values mimic realistic physiological changes in infected leaves.

---

## **4. Methodology**

### **4.1 Data Encoding**

Fagro-Detect uses **ZZFeatureMap** to embed the 4-dimensional feature vector into quantum states.
This encoding introduces entanglement, enabling richer interaction patterns between features.

### **4.2 Variational Ansatz**

The trainable circuit uses **RealAmplitudes** (4 qubits, 1 repetition).
This keeps the model expressive but stable for a small dataset.

### **4.3 Hybrid Optimization**

Training uses **COBYLA**, a classical gradient-free optimization algorithm suitable for shallow variational circuits and noisy cost landscapes.

### **4.4 Classifier**

The final model is built with Qiskit’s VQC class, combining:

* feature map
* variational ansatz
* optimizer
* binary classification output layer

---

## **5. Implementation**

Technologies used:

* Qiskit 1.x
* qiskit-machine-learning
* qiskit-algorithms
* Python 3.11
* Numpy
* Matplotlib

Pipeline:

1. Load dataset
2. Build quantum feature map
3. Build variational circuit
4. Initialize VQC
5. Train on 8 samples
6. Evaluate predictions
7. Visualize results

A full notebook is included in the repo.

---

## **6. Results**

After training, the VQC successfully learns patterns that differentiate healthy from diseased samples.
Accuracy varies depending on initialization, but the model consistently demonstrates:

* the ability to classify small datasets
* stable training on a shallow circuit
* meaningful separation in prediction patterns

This validates the potential of QML for low-data agricultural diagnostics.

---

## **7. Significance**

Fagro-Detect shows that:

1. **Quantum ML can operate effectively with tiny datasets**
   which is essential for rural agricultural systems where data collection is difficult.

2. **Variational circuits are practical entry-points into applied quantum computing**
   especially in noisy environments or early-stage hardware development.

3. **Agriculture is a high-impact and underserved application area**
   and quantum tools can contribute to improved crop monitoring, resilience, and yield stability.

---

## **8. Limitations and Future Work**

Potential improvements include:

* adding more synthetic samples
* exploring deeper ansätze
* comparing VQC results with classical baselines
* expanding to real leaf images using hybrid classical–quantum pipelines
* integrating more environmental features (humidity, sunlight patterns, etc.)

---

## **9. How to Run**

Clone:

```
git clone https://github.com/freddyfavour/fagro-detect
cd fagro-detect
```

Install dependencies:

```
pip install qiskit qiskit-machine-learning qiskit-algorithms matplotlib numpy
```

Run notebook:

```
jupyter notebook fagro.ipynb
```

---

## **10. Acknowledgements**

This project was completed under the **Africa Quantum Consortium x Ennovate Lab** Quantum Fellowship 2025.
It builds on concepts from Modules 1 through 7, especially quantum data encoding and variational quantum circuits.
