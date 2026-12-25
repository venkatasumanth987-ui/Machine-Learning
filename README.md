# Machine Learning | NumPy and vector operations

My first **Unified Mentor** worksheet explores how array shapes affect multiplication, from scaling a vector to computing a matrix product.

[![Open Notebook](https://img.shields.io/badge/Open_Notebook-26354F?style=for-the-badge&logo=jupyter&logoColor=white)](./Module_1_worksheet.ipynb)
[![Open in Colab](https://img.shields.io/badge/Open_in_Colab-57418B?style=for-the-badge&logo=googlecolab&logoColor=white)](https://colab.research.google.com/github/venkatasumanth987-ui/Machine-Learning/blob/main/Module_1_worksheet.ipynb)
[![Run Locally](https://img.shields.io/badge/Run_Locally-1565A7?style=for-the-badge&logo=python&logoColor=white)](#run-locally)

## Why does this product have 12 values?

Cell 8 reshapes `[22, 33, 44]` into a column and creates a row of four threes. Each row of the result contains four copies of the corresponding input value multiplied by three.


```mermaid
flowchart LR
    A[3 x 1 column] --> C[np.dot]
    B[1 x 4 row] --> C
    C --> D[3 x 4 matrix]
```

Try changing the row to `[1, 2, 3, 4]`. The first output row should become `[22, 44, 66, 88]`. Later cells multiply a matrix by its inverse and apply square root, square and exponential functions element by element.

## Run locally

From the repository folder, install NumPy and JupyterLab in a Python environment, then open the worksheet.

```sh
python -m pip install numpy jupyterlab
python -m jupyterlab Module_1_worksheet.ipynb
```

Run the cells in order so that later exercises can use the arrays defined at the beginning.
