![Python](https://img.shields.io/badge/python-3670A0?style=for-the-badge&logo=python&logoColor=ffdd54)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white)
![NumPy](https://img.shields.io/badge/numpy-%23013243.svg?style=for-the-badge&logo=numpy&logoColor=white)
![Pandas](https://img.shields.io/badge/pandas-%23150458.svg?style=for-the-badge&logo=pandas&logoColor=white)
![Plotly](https://img.shields.io/badge/Plotly-%233F4F75.svg?style=for-the-badge&logo=plotly&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-%23F7931E.svg?style=for-the-badge&logo=scikit-learn&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white)
![Data Analysis](https://img.shields.io/badge/Data%20Analysis-4382DF?style=for-the-badge)
![Machine Learning](https://img.shields.io/badge/Machine%20Learning-4647AE?style=for-the-badge)


# Data Science — Course Project Archive

A collection of four data science projects completed for my *Data Science* course, written in Python and organized as Jupyter notebooks. The projects progress from exploratory analysis and classical machine learning, through deep learning foundations (MLPs, CNNs, RNNs), to modern pipelines, imbalanced-data handling, and deep generative models. Each folder is self-contained and includes its notebooks, datasets (or dataset links), and figures.

## Projects at a Glance

| # | Project | Focus |
|---|---------|-------|
| 1 | [Exploratory Data Analysis & Feature Engineering](#1-exploratory-data-analysis--feature-engineering) | EDA, visualization, feature engineering, PCA |
| 2 | [Regression & Classification Modeling](#2-regression--classification-modeling) | Regression, binary & multiclass classification |
| 3 | [Deep Learning: MLPs, CNNs & RNNs](#3-deep-learning-mlps-cnns--rnns) | MLP, CNN, RNN fundamentals and experiments |
| 4 | [Pipelines, Imbalanced Data & Generative Models](#4-pipelines-imbalanced-data--generative-models) | Pipelines, imbalance, VAE, GAN |

---

## 1. Exploratory Data Analysis & Feature Engineering

An analysis of a real-world dataset of housing trades in Beijing, split across four notebooks to keep each stage clean and reviewable: **EDA & cleaning**, **comprehensive visualization**, **feature engineering & dimensionality reduction**, and a **bonus web-scraping** exercise.

**What I explored:**
- Cleaning a messy real-estate dataset: missing values, "unknown" sentinels, binary-to-integer conversion, and datetime parsing.
- Static and interactive visualization—correlation heatmaps, boxplots, Plotly maps, 3D scatter plots, and bubble charts—to surface spatial and temporal patterns.
- Feature engineering with derived metrics: `Property_Age`, `Distance_to_Center` (Haversine), and a `Convenience_Score`.
- Feature selection using Random Forest importance and Mutual Information, followed by PCA for dimensionality reduction.
- Key findings: a **location premium** that outweighs property size, a **historic/vintage premium** for 1950–1980 constructions, and a stratified market structure driven by discrete convenience factors.

📁 [`./Exploratory Data Analysis & Feature Engineering/`](./Exploratory%20Data%20Analysis%20%26%20Feature%20Engineering/)

---

## 2. Regression & Classification Modeling

A complete classical-ML workflow on the **Ames Iowa Housing** dataset, progressing from cleaning and feature engineering through three modeling tasks on the same data: **regression** (sale price), **binary classification** (fireplace), and **multiclass classification** (neighborhood).

**What I explored:**
- End-to-end preprocessing: column pruning, missing-value handling, outlier treatment, and three encoding strategies (ordinal, one-hot, target).
- Regression with linear and kernel SVMs; the effect of the kernel trick on non-linear price relationships.
- Binary and multiclass classification with linear SVM vs. kernel SVM, KNN, and decision trees.
- Model and metric selection: why the "best" model depends on the task, and how metrics such as R², RMSE, accuracy, precision/recall, and F1 trade off.
- Extending KNN and decision trees to multi-label problems, including a small footballer-classification exercise.

📁 [`./Regression & Classification Modeling/`](./Regression%20%26%20Classification%20Modeling/)

---

## 3. Deep Learning: MLPs, CNNs & RNNs

An introduction to deep learning through three architectures: **MLPs** for tabular classification and regression, **CNNs** for image classification, and **RNNs** for sequence modeling. Each architecture is paired with controlled experiments on the components that matter.

**What I explored:**
- **MLPs** on the cleaned Ames Iowa dataset: optimizers, learning-rate schedules, batch size, depth, width, activation functions, batch normalization, dropout, and L1/L2 weight regularization.
- **CNNs** on the Intel Image dataset: kernel size, stride, and number of filters, and how each affects feature extraction and accuracy.
- **RNNs** for sequence modeling: vanilla RNN vs. LSTM vs. GRU, sequence length, hidden size, single vs. stacked recurrent layers, bidirectionality, and inter-layer dropout.
- Reading training curves as diagnostic signals—distinguishing optimization failures, overfitting, and capacity limits.

📁 [`./Deep Learning - MLPs CNNs & RNNs/`](./Deep%20Learning%20-%20MLPs%20CNNs%20%26%20RNNs/)

---

## 4. Pipelines, Imbalanced Data & Generative Models

Three modern ML topics in one project: **end-to-end scikit-learn pipelines**, **handling imbalanced data**, and **deep generative models** (VAE, GAN) on Fashion MNIST.

**What I explored:**
- **Pipelines:** a custom `ColumnTransformer` with separate numerical, ordinal, and nominal sub-pipelines; four imputation strategies compared end-to-end; saving, loading, and verifying the trained pipeline.
- **Imbalance:** random undersampling, random oversampling, SMOTE (with K-neighbor sweeps), and cost-sensitive learning, compared on the same evaluation protocol.
- **VAE:** the reparameterization trick, reconstruction vs. KL-divergence trade-off, and β-VAE as a knob for disentanglement.
- **GAN:** generator and discriminator design, loss functions and optimizers, training-loop diagnostics, final sample generation, and latent-space interpolation.

📁 [`./Pipelines Imbalanced Data & Generative Models/`](./Pipelines%20Imbalanced%20Data%20%26%20Generative%20Models/)

---

## Tools

All projects were written in **Python** and organized as **Jupyter notebooks**. The classical-ML projects use **NumPy**, **Pandas**, **scikit-learn**, **Plotly**, and **Matplotlib**; the deep-learning projects use **PyTorch**. Datasets are either included in each project's folder or linked in the corresponding notebook.
