# ML Algorithms From Scratch

> Machine learning algorithms implemented from scratch in Python — no sklearn, no shortcuts.

![Python](https://img.shields.io/badge/Python-3.x-blue?style=flat-square&logo=python)
![NumPy](https://img.shields.io/badge/NumPy-1.x-purple?style=flat-square&logo=numpy)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-orange?style=flat-square&logo=jupyter)
![From Scratch](https://img.shields.io/badge/Built-From%20Scratch-green?style=flat-square)

---

## 📂 Project Structure
```
ML_ALGOS_FROM_SCRATCH/
├──  LinearRegression/
├──  LogisticRegression/
├──  PolynomialRegression/
├──  2LayerNeuralNetwork.ipynb
└──  README.md
```

---

## Algorithms Covered

### Linear Regression
- Implemented gradient descent from scratch
- Manual cost function (MSE) computation
- Visualizing the loss curve and predictions
- No use of `sklearn` or any ML library

### Logistic Regression
- Sigmoid activation implemented manually
- Binary classification with decision boundary visualization
- Log-loss / binary cross-entropy cost function
- Gradient descent optimization loop

### Polynomial Regression
- Feature mapping to higher-degree polynomials
- Understanding overfitting vs underfitting
- Regularization (L2) to control model complexity
- Comparison of different polynomial degrees

### 2-Layer Neural Network
- Full forward propagation implemented manually
- Backpropagation with chain rule from scratch
- Weight initialization strategies
- Activation functions: Sigmoid / ReLU
- Trained on a custom dataset end-to-end

---

## Getting Started

### Prerequisites

- Python 3.x
- NumPy
- Matplotlib
- Jupyter Notebook

### Installation

```bash

git clone https://github.com/yourusername/ML_ALGOS_FROM_SCRATCH
cd ML_ALGOS_FROM_SCRATCH
pip install numpy matplotlib jupyter
jupyter notebook

```

---

## Purpose

This repository is built purely for **learning and understanding**.

Every algorithm is implemented from **first principles** — no high-level libraries like `scikit-learn`. The goal is to deeply understand the math and mechanics behind each model: how weights update, how loss flows backward, and why these algorithms actually work.

If you're learning ML and want to go beyond calling `.fit()`, this repo is for you.

---

## Concepts Practiced

| Concept | Algorithms |
|---|---|
| Gradient Descent | Linear, Logistic, Polynomial Regression |
| Cost Functions | MSE, Log-Loss |
| Backpropagation | 2-Layer Neural Network |
| Regularization | Polynomial Regression |
| Activation Functions | Neural Network (Sigmoid, ReLU) |
| Feature Engineering | Polynomial Regression |

---

## Tech Stack

- **Language**: Python 3.x
- **Libraries**: NumPy, Matplotlib (only for math & plotting)
- **Environment**: Jupyter Notebook
- **No**: scikit-learn, TensorFlow, PyTorch, or any ML framework

---

## Acknowledgements

Inspired by Andrew Ng's Machine Learning course and the belief that you don't truly understand an algorithm until you've built it yourself.

---

*Built with curiosity, math, and way too many print statements.*