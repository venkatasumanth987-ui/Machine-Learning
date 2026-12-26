# Machine Learning | NumPy and vector operations

This Unified Mentor worksheet introduces the NumPy operations behind machine learning calculations. Start with three numbers and see how the shape of an array changes the result of multiplication.

[![Open Notebook](https://github.com/venkatasumanth987-ui/Machine-Learning/raw/1c9be403075218b651157444401d0fdc8b99e68b/docs/readme/open-notebook.svg)](./Module_1_worksheet.ipynb)
[![Open in Colab](https://github.com/venkatasumanth987-ui/Machine-Learning/raw/1c9be403075218b651157444401d0fdc8b99e68b/docs/readme/open-in-colab.svg)](https://colab.research.google.com/github/venkatasumanth987-ui/Machine-Learning/blob/main/Module_1_worksheet.ipynb)
[![Download ZIP](https://github.com/venkatasumanth987-ui/Machine-Learning/raw/1c9be403075218b651157444401d0fdc8b99e68b/docs/readme/download-zip.svg)](https://github.com/venkatasumanth987-ui/Machine-Learning/archive/refs/heads/main.zip)

## The problem

The same three values can produce three products, a single number or a matrix. When working with feature vectors, checking the shape before multiplication helps catch mistakes that can otherwise look like valid results.

## How it works

### 1. Create and scale a vector

Import NumPy as `np`. The worksheet first creates two arrays, then reassigns `n1` to the values used below. Run the cells in order so each calculation uses the intended array.

```python
import numpy as np
n1 = np.array([22, 33, 44])
print(n1 + [2, 2, 2])             # [24 35 46]
print(n1 - [2, 3, 4])             # [20 30 40]
print(n1 * 25)                    # [550 825 1100]
print(np.multiply(n1, [11, 12, 13]))  # [242 396 572]
```

### 2. Compare a dot product with a matrix product

The shape of `n1` is `(3,)`. Transposing a one-dimensional array leaves its shape unchanged, so `np.dot(n1, n1.T)` returns the sum of squares, **3509**. Reshaping both inputs makes the row and column dimensions explicit.

```python
a = n1.reshape(3, 1)
b = np.array([3, 3, 3, 3]).reshape(1, 4)
print(np.dot(a, b))  # Three rows of four values each
```

The first row contains four copies of 66. Change the second input to `[1, 2, 3, 4]` and the first row becomes `[22, 44, 66, 88]`.

## Languages and tools

| Tool | Role |
| --- | --- |
| Python | Runs the worksheet cells. |
| NumPy | Creates arrays and performs vector and matrix operations. |
| JupyterLab or Google Colab | Runs the notebook interactively. |

## Project structure

```text
Machine-Learning/
└── Module_1_worksheet.ipynb
    ├── Array creation and arithmetic
    ├── Reshaping and dot products
    └── Matrix inverse and element-wise functions
```

## Run locally

Use Python 3 in a virtual environment, or open the notebook with the Colab button.

```bash
git clone https://github.com/venkatasumanth987-ui/Machine-Learning.git
cd Machine-Learning
python -m pip install numpy jupyterlab
python -m jupyterlab Module_1_worksheet.ipynb
```

## Notes and resources

The final exercises use `np.linalg.inv` to invert a square matrix and `np.round` to display its product with the inverse as an identity matrix. Try `np.sqrt`, `np.square` and `np.exp` on the same matrix to see how each function acts on individual entries.

The worksheet comment lists 3059 for the dot product. The arithmetic gives `484 + 1089 + 1936 = 3509`.

## About the author

**[B Venkata Sumanth](https://github.com/venkatasumanth987-ui)**

I work on data analytics, machine learning and web applications. I enjoy turning a practical question into a project that others can run, explore and learn from.
