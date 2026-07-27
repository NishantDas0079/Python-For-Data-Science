<div align="center">

# 🐍 Python for Data Science

<img src="https://raw.githubusercontent.com/github/explore/main/topics/python/python.png" alt="Python" width="80" />

### *A complete, beginner-friendly guide to the Python ecosystem for Data Science*

[![Python](https://img.shields.io/badge/Python-3.8%2B-blue?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=for-the-badge)](https://opensource.org/licenses/MIT)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg?style=for-the-badge)](http://makeapullrequest.com)
[![Maintenance](https://img.shields.io/badge/Maintained-Yes-green?style=for-the-badge)](https://github.com/)
[![Made with ❤️](https://img.shields.io/badge/Made%20with-%E2%9D%A4%EF%B8%8F-red?style=for-the-badge)](https://github.com/)

> *"Data is the new oil, and Python is the refinery."*

</div>

---

## 📑 Table of Contents

- [🌟 Introduction](#-introduction)
- [❓ Why Python for Data Science?](#-why-python-for-data-science)
- [📦 The Python Data Science Stack](#-the-python-data-science-stack)
- [🚀 Installation & Setup](#-installation--setup)
- [📚 Core Libraries — Deep Dive](#-core-libraries--deep-dive)
  - [1️⃣ NumPy — Numerical Computing](#1%EF%B8%8F%E2%83%A3-numpy--numerical-computing)
  - [2️⃣ Pandas — Data Manipulation](#2%EF%B8%8F%E2%83%A3-pandas--data-manipulation)
  - [3️⃣ Matplotlib — Visualization Foundations](#3%EF%B8%8F%E2%83%A3-matplotlib--visualization-foundations)
  - [4️⃣ Seaborn — Statistical Visualization](#4%EF%B8%8F%E2%83%A3-seaborn--statistical-visualization)
  - [5️⃣ Scikit-learn — Machine Learning](#5%EF%B8%8F%E2%83%A3-scikit-learn--machine-learning)
  - [6️⃣ SciPy — Scientific Computing](#6%EF%B8%8F%E2%83%A3-scipy--scientific-computing)
  - [7️⃣ TensorFlow — Deep Learning](#7%EF%B8%8F%E2%83%A3-tensorflow--deep-learning)
  - [8️⃣ PyTorch — Deep Learning Research](#8%EF%B8%8F%E2%83%A3-pytorch--deep-learning-research)
  - [9️⃣ Plotly — Interactive Charts](#9%EF%B8%8F%E2%83%A3-plotly--interactive-charts)
  - [🔟 Streamlit — Data Apps](#-streamlit--data-apps)
- [🧰 Specialized Libraries](#-specialized-libraries)
- [🗺️ Learning Roadmap](#%F0%9F%97%BA-learning-roadmap)
- [📂 Suggested Project Structure](#-suggested-project-structure)
- [💡 Sample End-to-End Workflow](#-sample-end-to-end-workflow)
- [📖 Resources](#-resources)
- [🤝 Contributing](#-contributing)
- [📜 License](#-license)
- [⭐ Support](#-support)

---

## 🌟 Introduction

Welcome to **Python for Data Science** — your one-stop reference for the libraries, tools, and workflows that power modern data science. Whether you're a complete beginner writing your first `import pandas as pd` or an experienced practitioner looking for a quick refresher, this repository has something for you.

This README doubles as a **cheat sheet** and a **learning map**. Each section includes a *what*, a *why*, and a *how* — so you don't just memorize functions, you understand the role each library plays in the data science lifecycle.

---

## ❓ Why Python for Data Science?

| Reason | Details |
|--------|---------|
| 🧑‍🤝‍🧑 **Massive Community** | Millions of developers, contributors, and learners worldwide |
| 📚 **Rich Ecosystem** | 400,000+ packages on PyPI covering every niche of data work |
| 🔬 **Industry Standard** | Used by Google, Netflix, NASA, Spotify, and virtually every research lab |
| 📈 **Readable Syntax** | English-like code that's easy to learn and even easier to maintain |
| 🤖 **End-to-End** | From data collection → analysis → modeling → deployment — all in one language |
| 🛠️ **Tooling** | Jupyter, VS Code, PyCharm, Google Colab — best-in-class developer tools |

---

## 📦 The Python Data Science Stack

| # | Library | Main Purpose | Category |
|---|---------|--------------|----------|
| 1 | **NumPy** | Numerical computing, arrays, linear algebra | Core |
| 2 | **Pandas** | Data cleaning, manipulation, and analysis | Core |
| 3 | **Matplotlib** | Basic data visualization | Core |
| 4 | **Seaborn** | Statistical data visualization | Core |
| 5 | **Plotly** | Interactive charts and dashboards | Visualization |
| 6 | **SciPy** | Scientific computing and optimization | Core |
| 7 | **Scikit-learn** | Machine Learning algorithms | ML |
| 8 | **Statsmodels** | Statistical modeling and hypothesis testing | Statistics |
| 9 | **TensorFlow** | Deep Learning | Deep Learning |
| 10 | **Keras** | High-level Deep Learning API | Deep Learning |
| 11 | **PyTorch** | Deep Learning and AI research | Deep Learning |
| 12 | **XGBoost** | Gradient Boosting for structured data | ML |
| 13 | **LightGBM** | Fast gradient boosting | ML |
| 14 | **CatBoost** | Gradient boosting for categorical data | ML |
| 15 | **OpenCV** | Computer Vision | Vision |
| 16 | **Pillow (PIL)** | Image processing | Vision |
| 17 | **NLTK** | Natural Language Processing | NLP |
| 18 | **spaCy** | Industrial NLP | NLP |
| 19 | **Transformers** | Pretrained LLMs and NLP models | NLP |
| 20 | **Hugging Face Datasets** | ML datasets | Data |
| 21 | **Dask** | Parallel Data Processing | Big Data |
| 22 | **Polars** | High-performance DataFrames | Big Data |
| 23 | **PySpark** | Big Data Processing | Big Data |
| 24 | **NetworkX** | Graph analysis | Graph |
| 25 | **GeoPandas** | Geospatial data | Geo |
| 26 | **Bokeh** | Interactive visualization | Visualization |
| 27 | **Dash** | Data science web dashboards | Web |
| 28 | **Streamlit** | Data apps and ML demos | Web |
| 29 | **Gradio** | AI model interfaces | Web |
| 30 | **SQLAlchemy** | Database connectivity | Data |
| 31 | **BeautifulSoup** | Web scraping | Scraping |
| 32 | **Scrapy** | Large-scale web scraping | Scraping |
| 33 | **Requests** | HTTP requests for APIs | Scraping |
| 34 | **yfinance** | Stock market data | Finance |
| 35 | **Prophet** | Time-series forecasting | Forecasting |

---

## 🚀 Installation & Setup

### 1. Install Python
Download Python 3.8+ from [python.org](https://www.python.org/downloads/) or use a version manager like [pyenv](https://github.com/pyenv/pyenv).

```bash
python --version
# Python 3.11.x
```

### 2. Create a Virtual Environment (Recommended)
```bash
python -m venv ds-env
source ds-env/bin/activate        # macOS/Linux
ds-env\Scripts\activate           # Windows
```

### 3. Install Core Libraries
```bash
pip install numpy pandas matplotlib seaborn scikit-learn scipy
```

### 4. Install Everything (The Full Stack)
```bash
pip install numpy pandas matplotlib seaborn plotly scipy scikit-learn \
            statsmodels tensorflow keras torch xgboost lightgbm catboost \
            opencv-python pillow nltk spacy transformers datasets \
            dask polars pyspark networkx geopandas bokeh dash \
            streamlit gradio sqlalchemy beautifulsoup4 scrapy requests \
            yfinance prophet
```

### 5. Or Use the Requirements File
```bash
pip install -r requirements.txt
```

### 6. Launch Jupyter Notebook
```bash
pip install jupyter
jupyter notebook
```

> 💡 **Pro tip:** New to notebooks? Try [Google Colab](https://colab.research.google.com/) — free GPU, no setup.

---

## 📚 Core Libraries — Deep Dive

### 1️⃣ NumPy — Numerical Computing

> **The foundation of every other data science library in Python.**

NumPy introduces the `ndarray`, a fast, memory-efficient multi-dimensional array, along with mathematical functions that operate on entire arrays without Python loops.

#### 🔧 Core Functions

| Function | Purpose |
|----------|---------|
| `np.array()` | Create an array from a list |
| `np.arange()` | Array with evenly spaced values |
| `np.linspace()` | Array with a specified number of evenly spaced values |
| `np.zeros()` | Array filled with zeros |
| `np.ones()` | Array filled with ones |
| `np.mean()` | Average of elements |
| `np.sum()` | Sum of elements |
| `np.max()` / `np.min()` | Maximum / minimum value |
| `np.dot()` | Dot product of two arrays |
| `np.sqrt()` | Element-wise square root |

#### 💻 Quick Example
```python
import numpy as np

# Create arrays
a = np.array([1, 2, 3, 4, 5])
b = np.linspace(0, 1, 5)              # [0. 0.25 0.5 0.75 1.]
zeros = np.zeros((3, 3))              # 3x3 matrix of zeros
ones = np.ones((2, 4))                # 2x4 matrix of ones

# Reshape and math
matrix = np.arange(12).reshape(3, 4)
print(matrix.sum(axis=0))             # column sums
print(np.sqrt(matrix))                # element-wise sqrt
print(np.dot(a, a))                   # 55
```

---

### 2️⃣ Pandas — Data Manipulation

> **The single most important library for any data scientist.**

Pandas provides `Series` (1D) and `DataFrame` (2D) data structures, with tools for reading, cleaning, transforming, and aggregating tabular data.

#### 🔧 Core Functions

| Function | Purpose |
|----------|---------|
| `pd.read_csv()` | Read a CSV file |
| `pd.read_excel()` | Read an Excel file |
| `df.head()` / `df.tail()` | First / last n rows |
| `df.info()` | Column types and null counts |
| `df.describe()` | Summary statistics |
| `df.columns` | Column names |
| `df.shape` | Dimensions (rows, cols) |
| `df.drop()` | Remove rows or columns |
| `df.rename()` | Rename columns |
| `df.sort_values()` | Sort by one or more columns |
| `df.groupby()` | Split-apply-combine |
| `df.merge()` | SQL-style joins |
| `df.fillna()` | Handle missing values |
| `df.dropna()` | Drop missing values |
| `df.value_counts()` | Frequency of unique values |

#### 💻 Quick Example
```python
import pandas as pd

# Load data
df = pd.read_csv("data.csv")

# Inspect
print(df.head())
print(df.info())
print(df.describe())

# Clean
df = df.dropna()
df = df.rename(columns={"old": "new"})

# Transform
df["total"] = df["price"] * df["qty"]
summary = df.groupby("category")["total"].sum().sort_values(ascending=False)
print(summary)
```

---

### 3️⃣ Matplotlib — Visualization Foundations

> **The grandfather of Python visualization — every other plotting library builds on it.**

#### 🔧 Core Functions

| Function | Purpose |
|----------|---------|
| `plt.plot()` | Line plot |
| `plt.scatter()` | Scatter plot |
| `plt.bar()` | Bar chart |
| `plt.hist()` | Histogram |
| `plt.pie()` | Pie chart |
| `plt.xlabel()` / `plt.ylabel()` | Axis labels |
| `plt.title()` | Plot title |
| `plt.legend()` | Legend |
| `plt.show()` | Render the plot |

#### 💻 Quick Example
```python
import matplotlib.pyplot as plt

x = [1, 2, 3, 4, 5]
y = [10, 20, 25, 30, 40]

plt.figure(figsize=(8, 5))
plt.plot(x, y, marker="o", color="teal", label="Trend")
plt.xlabel("Quarter")
plt.ylabel("Revenue ($K)")
plt.title("Quarterly Revenue")
plt.legend()
plt.grid(True, linestyle="--", alpha=0.5)
plt.show()
```

---

### 4️⃣ Seaborn — Statistical Visualization

> **Beautiful default styles and one-liners for complex statistical plots.**

#### 🔧 Core Functions

| Function | Purpose |
|----------|---------|
| `sns.scatterplot()` | Scatter plot with hue/size encoding |
| `sns.lineplot()` | Line plot with confidence intervals |
| `sns.barplot()` | Bar chart with aggregation |
| `sns.boxplot()` | Box-and-whisker plot |
| `sns.histplot()` | Histogram with KDE option |
| `sns.heatmap()` | Correlation or matrix heatmap |
| `sns.pairplot()` | Pairwise relationships |
| `sns.countplot()` | Counts of categorical values |

#### 💻 Quick Example
```python
import seaborn as sns
import pandas as pd

df = pd.read_csv("iris.csv")
sns.set_theme(style="darkgrid")

# Pairwise relationships colored by class
sns.pairplot(df, hue="species")

# Correlation heatmap
sns.heatmap(df.corr(), annot=True, cmap="coolwarm")
plt.show()
```

---

### 5️⃣ Scikit-learn — Machine Learning

> **The workhorse of classical machine learning in Python.**

#### 🔧 Core Functions

| Function | Purpose |
|----------|---------|
| `train_test_split()` | Split data into train/test sets |
| `model.fit()` | Train a model |
| `model.predict()` | Generate predictions |
| `model.score()` | Evaluate performance |
| `accuracy_score()` | Classification accuracy |

#### 💻 Quick Example
```python
from sklearn.model_selection import train_test_split
from sklearn.linear_model import LogisticRegression
from sklearn.metrics import accuracy_score, classification_report
from sklearn.datasets import load_iris

# Load data
X, y = load_iris(return_X_y=True)
X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.2, random_state=42)

# Train
model = LogisticRegression(max_iter=200)
model.fit(X_train, y_train)

# Evaluate
y_pred = model.predict(X_test)
print(f"Accuracy: {accuracy_score(y_test, y_pred):.2f}")
print(classification_report(y_test, y_pred))
```

---

### 6️⃣ SciPy — Scientific Computing

> **Built on NumPy — adds optimization, integration, statistics, and more.**

#### 🔧 Core Functions

| Function | Purpose |
|----------|---------|
| `stats.ttest_ind()` | Independent samples t-test |
| `stats.norm.pdf()` | Normal distribution PDF |
| `stats.norm.cdf()` | Normal distribution CDF |
| `stats.pearsonr()` | Pearson correlation + p-value |

#### 💻 Quick Example
```python
from scipy import stats

# Compare two groups
group_a = [12, 15, 14, 10, 13]
group_b = [18, 20, 17, 22, 19]
t_stat, p_value = stats.ttest_ind(group_a, group_b)
print(f"t = {t_stat:.3f}, p = {p_value:.4f}")

# Correlation
r, p = stats.pearsonr([1, 2, 3, 4, 5], [2, 4, 5, 4, 6])
print(f"r = {r:.3f}")
```

---

### 7️⃣ TensorFlow — Deep Learning

> **Google's open-source library for production-scale deep learning.**

#### 🔧 Core Functions

| Function | Purpose |
|----------|---------|
| `tf.keras.Sequential()` | Stack layers linearly |
| `model.compile()` | Configure the training process |
| `model.fit()` | Train the model |
| `model.predict()` | Generate predictions |
| `model.evaluate()` | Evaluate on test data |

#### 💻 Quick Example
```python
import tensorflow as tf

model = tf.keras.Sequential([
    tf.keras.layers.Dense(128, activation="relu", input_shape=(784,)),
    tf.keras.layers.Dropout(0.2),
    tf.keras.layers.Dense(10, activation="softmax")
])

model.compile(optimizer="adam",
              loss="sparse_categorical_crossentropy",
              metrics=["accuracy"])

# model.fit(X_train, y_train, epochs=10, validation_split=0.2)
# model.evaluate(X_test, y_test)
```

---

### 8️⃣ PyTorch — Deep Learning Research

> **Facebook's dynamic-graph deep learning framework — beloved by researchers.**

#### 🔧 Core Functions

| Function | Purpose |
|----------|---------|
| `torch.tensor()` | Create a tensor |
| `torch.nn.Linear()` | Fully connected layer |
| `loss.backward()` | Backpropagation |
| `optimizer.step()` | Update weights |

#### 💻 Quick Example
```python
import torch
import torch.nn as nn
import torch.optim as optim

# Simple linear regression
X = torch.tensor([[1.0], [2.0], [3.0], [4.0]])
y = torch.tensor([[2.0], [4.0], [6.0], [8.0]])

model = nn.Linear(1, 1)
criterion = nn.MSELoss()
optimizer = optim.SGD(model.parameters(), lr=0.01)

for epoch in range(100):
    pred = model(X)
    loss = criterion(pred, y)
    optimizer.zero_grad()
    loss.backward()
    optimizer.step()

print(f"Final loss: {loss.item():.4f}")
```

---

### 9️⃣ Plotly — Interactive Charts

> **When Matplotlib isn't enough — build interactive, browser-ready visualizations.**

#### 🔧 Core Functions

| Function | Purpose |
|----------|---------|
| `px.scatter()` | Interactive scatter |
| `px.bar()` | Interactive bar |
| `px.line()` | Interactive line |
| `px.pie()` | Interactive pie |

#### 💻 Quick Example
```python
import plotly.express as px
import pandas as pd

df = px.data.gapminder().query("year == 2007")
fig = px.scatter(df, x="gdpPercap", y="lifeExp",
                 size="pop", color="continent",
                 hover_name="country", log_x=True,
                 title="GDP vs Life Expectancy (2007)")
fig.show()
```

---

### 🔟 Streamlit — Data Apps

> **Turn Python scripts into shareable web apps in minutes — no HTML, CSS, or JS required.**

#### 🔧 Core Functions

| Function | Purpose |
|----------|---------|
| `st.title()` | App title |
| `st.write()` | Display any object |
| `st.button()` | A clickable button |
| `st.file_uploader()` | File upload widget |
| `st.dataframe()` | Show an interactive table |
| `st.plotly_chart()` | Render a Plotly figure |

#### 💻 Quick Example
```python
# app.py
import streamlit as st
import pandas as pd
import plotly.express as px

st.title("📊 My First Data App")

uploaded = st.file_uploader("Upload a CSV", type="csv")
if uploaded:
    df = pd.read_csv(uploaded)
    st.write("### Preview", df.head())
    fig = px.histogram(df, x=df.columns[0])
    st.plotly_chart(fig)
```

```bash
streamlit run app.py
```

---

## 🧰 Specialized Libraries

A quick reference for the rest of the stack — what each one is *for* and when to reach for it.

### 🤖 Machine Learning & Boosting
| Library | Use it when... |
|---------|----------------|
| **XGBoost** | You want top-tier performance on tabular/structured data |
| **LightGBM** | You need fast gradient boosting on large datasets |
| **CatBoost** | Your data has lots of categorical features |

### 🧠 Deep Learning
| Library | Use it when... |
|---------|----------------|
| **Keras** | You want a gentle, high-level API for fast prototyping |
| **Transformers** | You need state-of-the-art pretrained LLMs (BERT, GPT, etc.) |
| **Hugging Face Datasets** | You want one-liner access to thousands of ML datasets |

### 👁️ Computer Vision
| Library | Use it when... |
|---------|----------------|
| **OpenCV** | You need classic CV: filters, edge detection, object tracking |
| **Pillow (PIL)** | You need simple image I/O and basic transformations |

### 🗣️ Natural Language Processing
| Library | Use it when... |
|---------|----------------|
| **NLTK** | You're learning NLP fundamentals (tokenization, stemming, corpora) |
| **spaCy** | You need industrial-strength, fast NLP pipelines |
| **Transformers** | You need SOTA language models out of the box |

### 📊 Big Data & Performance
| Library | Use it when... |
|---------|----------------|
| **Dask** | You want familiar Pandas syntax on out-of-core data |
| **Polars** | You need blazing-fast DataFrames with a Rust engine |
| **PySpark** | You're working with truly massive distributed datasets |

### 🌍 Geospatial & Graphs
| Library | Use it when... |
|---------|----------------|
| **GeoPandas** | You're working with shapefiles, maps, or GPS data |
| **NetworkX** | You're analyzing networks, graphs, or relationships |

### 🎨 Visualization & Apps
| Library | Use it when... |
|---------|----------------|
| **Bokeh** | You need interactive, web-ready plots |
| **Dash** | You're building analytical web dashboards |
| **Gradio** | You want to demo an ML model with a UI in 5 lines |

### 🌐 Data Sourcing
| Library | Use it when... |
|---------|----------------|
| **SQLAlchemy** | You need to talk to SQL databases in Pythonic style |
| **BeautifulSoup** | You want to parse simple HTML quickly |
| **Scrapy** | You're scraping the web at industrial scale |
| **Requests** | You just need to call an API or download a file |
| **yfinance** | You're pulling stock/financial data from Yahoo |
| **Prophet** | You're forecasting time series with seasonality |

---

## 🗺️ Learning Roadmap

> **A suggested order for beginners — each step builds on the last.**

```text
🟢 Beginner
├── 1. Python basics (variables, loops, functions, OOP)
├── 2. NumPy (arrays, broadcasting, math)
├── 3. Pandas (DataFrames, cleaning, aggregation)
├── 4. Matplotlib (line, bar, scatter, histogram)
├── 5. Seaborn (statistical plots, heatmaps)
└── 6. SQL (joins, group by, window functions)

🟡 Intermediate
├── 7. Scikit-learn (regression, classification, clustering)
├── 8. Statsmodels (hypothesis testing, time series)
├── 9. XGBoost / LightGBM / CatBoost
├── 10. Plotly (interactive charts)
└── 11. Streamlit or Dash (build apps/dashboards)

🔴 Advanced
├── 12. TensorFlow or PyTorch (pick one, learn deeply)
├── 13. Transformers & Hugging Face
├── 14. OpenCV / Pillow (computer vision)
├── 15. NLP with spaCy / NLTK
├── 16. PySpark / Dask (big data)
└── 17. Deployment (Docker, FastAPI, cloud)
```

---

## 📂 Suggested Project Structure

A clean, scalable layout for any data science project:

```
python-for-data-science/
│
├── data/
│   ├── raw/                  # Original, immutable data
│   ├── processed/            # Cleaned, transformed data
│   └── external/             # Third-party data sources
│
├── notebooks/                # Jupyter notebooks for exploration
│   ├── 01_exploration.ipynb
│   ├── 02_cleaning.ipynb
│   └── 03_modeling.ipynb
│
├── src/                      # Reusable Python modules
│   ├── data/
│   │   └── load_data.py
│   ├── features/
│   │   └── build_features.py
│   ├── models/
│   │   ├── train.py
│   │   └── predict.py
│   └── visualization/
│       └── plots.py
│
├── tests/                    # Unit tests
│
├── app.py                    # Streamlit / Dash app entry point
├── requirements.txt          # Pinned dependencies
├── .gitignore
├── LICENSE
└── README.md
```

---

## 💡 Sample End-to-End Workflow

A typical data science project in 7 steps:

```python
# 1. Imports
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
import seaborn as sns
from sklearn.model_selection import train_test_split
from sklearn.ensemble import RandomForestClassifier
from sklearn.metrics import classification_report

# 2. Load
df = pd.read_csv("data/raw/dataset.csv")

# 3. Explore
print(df.shape)
print(df.info())
print(df.describe())
sns.pairplot(df, hue="target")

# 4. Clean
df = df.dropna()
df = pd.get_dummies(df, columns=["category"], drop_first=True)

# 5. Split
X = df.drop("target", axis=1)
y = df["target"]
X_train, X_test, y_train, y_test = train_test_split(
    X, y, test_size=0.2, random_state=42, stratify=y
)

# 6. Model
model = RandomForestClassifier(n_estimators=200, random_state=42)
model.fit(X_train, y_train)

# 7. Evaluate
y_pred = model.predict(X_test)
print(classification_report(y_test, y_pred))
```

---

## 📖 Resources

### 📘 Official Documentation
- [NumPy Docs](https://numpy.org/doc/) · [Pandas Docs](https://pandas.pydata.org/docs/) · [Matplotlib Docs](https://matplotlib.org/stable/contents.html)
- [Seaborn Docs](https://seaborn.pydata.org/) · [Scikit-learn Docs](https://scikit-learn.org/stable/) · [SciPy Docs](https://docs.scipy.org/doc/scipy/)
- [TensorFlow Docs](https://www.tensorflow.org/api_docs) · [PyTorch Docs](https://pytorch.org/docs/stable/index.html) · [Plotly Docs](https://plotly.com/python/)
- [Streamlit Docs](https://docs.streamlit.io/) · [Hugging Face Docs](https://huggingface.co/docs)

### 🎓 Free Courses
- [Kaggle Learn](https://www.kaggle.com/learn) — bite-sized, hands-on tracks
- [Google's Machine Learning Crash Course](https://developers.google.com/machine-learning/crash-course)
- [fast.ai — Practical Deep Learning](https://course.fast.ai/)
- [StatQuest (YouTube)](https://www.youtube.com/c/joshstarmer) — statistics explained clearly

### 📚 Books
- *Python for Data Analysis* — Wes McKinney (creator of Pandas)
- *Hands-On Machine Learning with Scikit-Learn, Keras, and TensorFlow* — Aurélien Géron
- *Deep Learning with Python* — François Chollet (creator of Keras)
- *Introduction to Statistical Learning* — James, Witten, Hastie, Tibshirani

### 🧪 Practice Datasets
- [Kaggle Datasets](https://www.kaggle.com/datasets)
- [UCI Machine Learning Repository](https://archive.ics.uci.edu/ml/index.php)
- [Hugging Face Datasets](https://huggingface.co/datasets)
- [Google Dataset Search](https://datasetsearch.research.google.com/)

---

## 🤝 Contributing

Contributions make the open-source community an amazing place to learn, inspire, and create. Any contribution you make is **greatly appreciated** 🙌

1. 🍴 Fork the repository
2. 🌿 Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. 💾 Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. 📤 Push to the branch (`git push origin feature/AmazingFeature`)
5. 🔁 Open a Pull Request

Have an idea for a new library section, a code example, or a learning tip? **Open an issue first** so we can discuss it.

---

## 📜 License

Distributed under the **MIT License**. See [`LICENSE`](./LICENSE) for more information.

```
MIT License

Copyright (c) 2024 Python for Data Science Contributors

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction...
```

---

## ⭐ Support

If this repository helped you, please **give it a star ⭐** — it motivates me to keep adding more content!

<div align="center">

### 🚀 *"The best way to learn data science is by doing data science."* 🚀

**[⬆ Back to Top](#-python-for-data-science)**

</div>

---

<sub>Built with ❤️ for the data science community · Last updated: 2026</sub>
