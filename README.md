# 🔢 MNIST Handwritten Digit Classifier

_A deep learning pipeline for recognizing handwritten digits using a fully-connected neural network built with TensorFlow and Keras._

---

## 📌 Table of Contents
- <a href="#overview">Overview</a>
- <a href="#objective">Objective</a>
- <a href="#dataset">Dataset</a>
- <a href="#tools--technologies">Tools & Technologies</a>
- <a href="#project-structure">Project Structure</a>
- <a href="#data-processing--pipeline">Data Processing & Pipeline</a>
- <a href="#model-training--evaluation">Model Training & Evaluation</a>
- <a href="#how-to-run-this-project">How to Run This Project</a>
- <a href="#future-scope">Future Scope</a>
- <a href="#author--contact">Author & Contact</a>

---

<h2><a class="anchor" id="overview"></a>Overview</h2>

This project builds a fully-connected (dense) neural network to classify handwritten digits from the MNIST dataset. It covers the full workflow — from dataset loading and visualization to preprocessing, model construction, training, and evaluation — using TensorFlow and Keras.

---

<h2><a class="anchor" id="objective"></a>Objective</h2>

To build a clean, well-structured deep learning pipeline that:
- Loads and explores the MNIST dataset with visual inspection of sample images.
- Preprocesses pixel data through normalization and one-hot encodes labels.
- Constructs and trains a Sequential neural network with dense layers.
- Evaluates the model on unseen test data and reports final accuracy.

---

<h2><a class="anchor" id="dataset"></a>Dataset</h2>

- **Source:** `tensorflow.keras.datasets.mnist` (auto-downloaded).
- **Training set:** 60,000 grayscale images of size 28×28 pixels.
- **Test set:** 10,000 grayscale images of size 28×28 pixels.
- **Classes:** 10 (digits 0–9).
- **Target Variable:** Digit label (one-hot encoded for training).

---

<h2><a class="anchor" id="tools--technologies"></a>Tools & Technologies</h2>

- **Programming Language:** Python 3.13
- **Libraries:** TensorFlow / Keras, Matplotlib
- **Environment:** Jupyter Notebook (Anaconda)
- **Concepts:** Data Normalization, One-Hot Encoding, Sequential API, Dense Layers, ReLU & Softmax Activations, Categorical Crossentropy, Adam Optimizer

---

<h2><a class="anchor" id="project-structure"></a>Project Structure</h2>

```text
mnist-digit-classifier/
│
├── README.md
│
├── Tensorflow_installation.ipynb   # TensorFlow setup verification
├── visualizing_MNIST.ipynb         # Dataset loading and sample visualization
└── Minst_Neural_Network.ipynb      # Model building, training, and evaluation
```

---

<h2><a class="anchor" id="data-processing--pipeline"></a>Data Processing & Pipeline</h2>

**Visualization (`visualizing_MNIST.ipynb`):** Loaded the MNIST dataset and displayed the first 10 training samples in a row using Matplotlib, confirming correct label-to-image alignment before any modelling.

**Normalization:** Pixel values (originally 0–255) were scaled to the range [0, 1] by dividing by 255, stabilizing gradient descent during training.

**Label Encoding:** Integer labels were converted into one-hot encoded vectors using `to_categorical` (e.g., digit `3` → `[0,0,0,1,0,0,0,0,0,0]`), required for the softmax output layer with categorical crossentropy loss.

---

<h2><a class="anchor" id="model-training--evaluation"></a>Model Training & Evaluation</h2>

**Architecture:**

| Layer   | Type    | Units | Activation |
|---------|---------|-------|------------|
| Input   | Input   | (28, 28) | — |
| Flatten | Flatten | 784   | — |
| Hidden  | Dense   | 128   | ReLU |
| Output  | Dense   | 10    | Softmax |

**Training Configuration:**
- Optimizer: `Adam`
- Loss: `categorical_crossentropy`
- Epochs: `5`
- Batch Size: `32`

**Results:**

| Epoch | Training Accuracy | Training Loss |
|-------|-------------------|---------------|
| 1     | 92.62%            | 0.2573        |
| 2     | 96.73%            | 0.1118        |
| 3     | 97.70%            | 0.0766        |
| 4     | 98.21%            | 0.0578        |
| 5     | 98.69%            | 0.0440        |

**Final Test Accuracy: 97.56%**

---

<h2><a class="anchor" id="how-to-run-this-project"></a>How to Run This Project</h2>

Clone the repository:

```bash
git clone https://github.com/tamimikbalcontact-prog/mnist-digit-classification-ipynb
```

Install the required dependencies:

```bash
pip install tensorflow matplotlib
```

Run the notebooks in order:

1. `Tensorflow_installation.ipynb` — verify your TensorFlow setup.
2. `visualizing_MNIST.ipynb` — explore and visualize the dataset.
3. `Minst_Neural_Network.ipynb` — train and evaluate the model.

> **Note:** The MNIST dataset will be automatically downloaded by Keras on first run (~11 MB).

---

<h2><a class="anchor" id="future-scope"></a>Future Scope</h2>

- Add Convolutional layers (`Conv2D`, `MaxPooling2D`) to build a CNN for higher accuracy.
- Implement Dropout regularization to reduce overfitting on longer training runs.
- Extend training to more epochs with a learning rate scheduler.
- Deploy the trained model as a web app where users can draw a digit and get a live prediction.

---

<h2><a class="anchor" id="author--contact"></a>Author & Contact</h2>

Md. Tamim Ikbal  
Data Science  
📧 Email: tamimikbal.contact@gmail.com