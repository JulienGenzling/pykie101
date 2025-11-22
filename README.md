# 📚 pykie101: Your First Steps into Python and Data Science

Welcome to **pykie101**, a practical, hands-on course designed to take you from a command-line novice to someone capable of executing a full-stack data science workflow. We focus on essential tools, real-world data, and the most impactful libraries used in the industry today.

---

## 🗺️ Course Outline

This course is structured into six modules, building foundational knowledge and progressively introducing more complex topics.

## Module 0 — Essential Foundations (Terminal, Git, Venv)
*(This module is a mandatory setup guide for all subsequent sessions.)*

| Topic | Description | Tools Covered |
| :--- | :--- | :--- |
| **Session 0.0 – Setup & Tools** | Explanations of basic terminal commands, essential Git workflow, and managing project environments with Python's `venv`. | Terminal (CLI), Git, `venv` |

---

## Module 1 — Python Basics in Jupyter

Learn the core syntax and structures of the Python language, working interactively within Jupyter Notebooks.

| Session | Key Concepts | Hands-on Practice |
| :--- | :--- | :--- |
| **1.1 – First Steps in Python** | Variables, numbers, strings, printing, comments, basic arithmetic, `type()` and casting. | Simple exercises and mini-quizzes to solidify fundamentals. |
| **1.2 – Data Structures & Logic** | Lists, tuples, dictionaries, indexing, slicing, `for`/`while` loops, `if`/`elif`/`else` conditions, function definition, parameters, and return values. | Counting items, manipulating dictionaries, and implementing simple functions. |
| **1.3 – Working with Files** | Reading and writing text files, using `with open(...)`, handling folders and paths. | Realistic example: Loading and parsing a CSV file using **pure Python** (before Pandas). |

---

## Module 2 — The Data Science Toolbox

Master the essential libraries for data manipulation and visualization.

| Session | Key Concepts | Datasets & Tools |
| :--- | :--- | :--- |
| **2.1 – The Pandas Masterclass (Basics)** | Loading CSV files, inspecting DataFrames (`.head()`, `.describe()`, `.info()`), column selection, row filtering, handling missing data, and creating new features. | **Iris** or **Titanic** dataset |
| **2.2 – Data Visualization** | Creating histograms, barplots, scatterplots, boxplots, and pairplots. Calculating correlation matrices (`.corr()`) and visualizing them with heatmaps. | **Iris / Titanic / Penguins** datasets, **Matplotlib, Seaborn** |

---

## Module 3 — Machine Learning Basics (Tabular Focus)

Dive into supervised and unsupervised learning, starting with classic machine learning algorithms.

| Session | Key Concepts | Models & Techniques |
| :--- | :--- | :--- |
| **3.1 – Intro to ML & Train/Test Split** | Understanding models, features vs. labels, supervised vs. unsupervised learning, **train/test split**, `StandardScaler`, **Logistic Regression**, confusion matrix, and accuracy. | **Penguins** dataset, **Scikit-Learn** |
| **3.2 – Tree-Based Models** | Intuitive explanation of **Decision Trees**, implementing **RandomForest** and your **first XGBoost model**. Analyzing feature importance. | **Titanic / Penguin** datasets, **Scikit-Learn, XGBoost** |
| **3.3 – Unsupervised Learning: PCA & Clustering** | Standardization, **PCA** intuition (variance, projection) and 2D visualization, **KMeans clustering**, and comparison against ground truth. | **Wine** or **Iris** dataset |

---

## Module 4 — Mini-Data Science Project (Applied from A to Z)

Apply everything you've learned to a single, complete project, mimicking a real-world data science workflow.

| Option | Dataset | Project Goal | Workflow Focus |
| :--- | :--- | :--- | :--- |
| **A** | **Airbnb Prices** (InsideAirbnb) | Predict the price of an Airbnb listing. | Data exploration, feature engineering, correlation analysis, and prediction using **XGBoost**. |
| **B** | **Diabetes Progression** (Scikit-Learn) | Predict the progression of diabetes in patients. | Similar end-to-end workflow: cleaning, exploration, modeling, and evaluation. |

---

## Module 5 — Light Intro to Computer Vision

An awareness module to introduce how computers process and interpret visual data.

| Session | Key Concepts | Tools & Concepts |
| :--- | :--- | :--- |
| **5.1 – How Computers See Images** | Pixels, loading and visualizing images in **NumPy**, simple classification with a pre-trained **CNN** (in Keras), and showing feature maps. | **MNIST** digits dataset |
| **5.2 – Transfer Learning Demo** | Using pre-trained models (**ResNet/MobileNet**), high-level explanation of embeddings and convolution/filters. **No deep math required.** | **CIFAR-10** or similar image dataset |

---

## Module 6 — Intro to LLMs & Text ML (Fun Finale)

Explore the world of natural language processing (NLP) and modern Large Language Models (LLMs).

| Session | Key Concepts | Techniques & Tools |
| :--- | :--- | :--- |
| **6.1 – NLP Basics** | Text processing pipeline: text → tokens → features, **Bag-of-words** (BoW), training a text classifier (e.g., **Logistic Regression**). | **IMDB reviews** or **SMS Spam** dataset |
| **6.2 – What Are Large Language Models?** | Word embeddings, **Transformers** (concept only), **Attention** explained visually, using the **HuggingFace pipeline** for practical tasks. | Sentiment analysis, zero-shot classification, text generation. |

### 🚀 Optional Fun Assignment
Put your skills into a small, functional app: Build a mini-app (Jupyter-only) that takes **input text**, **classifies its sentiment**, and **visualizes the probability scores**.

---

## 🤝 Prerequisites

* A laptop/computer with internet access.
* Basic familiarity with installing software (Anaconda or Python).
* **Completion of Module 0** (Setting up the Terminal and Git).

We're excited to start this journey with you!