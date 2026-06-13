# ML From Scratch — NumPy Implementations

> Implementing core Machine Learning algorithms **from scratch using NumPy** — no sklearn, no shortcuts.  
> Based on [Andrew Ng's ML Specialization](https://www.coursera.org/specializations/machine-learning-introduction) (DeepLearning.AI × Coursera).

---

## Why From Scratch?

Anyone can call `sklearn.fit()`. Building from scratch means understanding:
- what the math actually does
- why gradient descent converges (or doesn't)
- what backpropagation is computing at every layer

This repo is that proof.

---

## Progress

| Algorithm | Folder | Status | Key Concepts |
|---|---|---|---|
| Linear Regression (Univariate) | `course1/week1_linear_regression` | ✅ Done | Cost function, Gradient Descent |
| Linear Regression (Multivariate) | `course1/week2_multivariate_regression` | ✅ Done | Vectorization, Feature Scaling, Z-score Normalization |
| Logistic Regression | `course1/week3_logistic_regression` | ✅ Done | Sigmoid, Binary Cross-Entropy, L2 Regularization |
| Neural Network — Forward Propagation | `course2/week1_neural_networks_forward_prop` | ✅ Done | ReLU, Sigmoid, Matrix Multiplication, Layer Architecture |
| Neural Network — Backpropagation | `course2/week2_backpropagation` | 🔄 In Progress | Chain Rule, Gradient Computation |

---

## Repo Structure

```
ml-from-scratch/
│
├── course1-supervised-ml/
│   ├── week1_linear_regression/
│   │   ├── linear_regression.py
│   │   └── notes.md
│   ├── week2_multivariate_regression/
│   │   ├── multivariate_regression.py
│   │   └── notes.md
│   └── week3_logistic_regression/
│       ├── logistic_regression.py
│       └── notes.md
│
├── course2-advanced-algorithms/
│   └── week1_neural_networks_forward_prop/
│       ├── neural_network.py
│       └── notes.md
│
├── utils/
│   └── helper_functions.py
│
└── README.md
```

---

## Stack

- **Language:** Python 3.x
- **Core Library:** NumPy (vectorized operations only — no loops where avoidable)
- **Visualization:** Matplotlib
- **Environment:** Jupyter Notebook / Google Colab

---

## Key Implementation Details

### Linear Regression
- Gradient descent implemented with full vectorization using NumPy dot products
- Cost function: Mean Squared Error (MSE)
- Feature normalization via Z-score scaling

### Logistic Regression
- Sigmoid activation computed numerically stable
- Loss: Binary cross-entropy
- L2 regularization term added to cost and gradient

### Neural Network (Forward Propagation)
- Supports arbitrary layer configurations `[n_input, n_hidden..., n_output]`
- Activation functions: ReLU (hidden layers), Sigmoid (output)
- All computations via NumPy matrix multiplication — no loops over layers

---

## Running the Code

```bash
git clone https://github.com/Itzmemanish01/ml-from-scratch.git
cd ml-from-scratch
pip install numpy matplotlib
python course1-supervised-ml/week1_linear_regression/linear_regression.py
```

---

## What's Next

- [ ] Backpropagation from scratch (Course 2, Week 2)
- [ ] Multi-class classification (Softmax)
- [ ] Full neural network training loop (forward + backward + update)

---

## Connect

**Manish Dangi**  
B.Tech Mathematics and Computing — IIIT Bhagalpur (2024–2028)  
[GitHub](https://github.com/Itzmemanish01) · [LinkedIn](https://linkedin.com/in/YOUR-LINKEDIN-HERE) · [Email](mailto:manishdan7746@gmail.com)
