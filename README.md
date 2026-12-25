# Machine Learning | NumPy and vector operations

My first **Unified Mentor** worksheet explores how array shapes affect multiplication, from scaling a vector to computing a matrix product.

[Open the Jupyter notebook](./Module_1_worksheet.ipynb)

## Why does this product have 12 values?

Cell 8 reshapes `[22, 33, 44]` into a column and creates a row of four threes. Each row of the result contains four copies of the corresponding input value multiplied by three.

[![NumPy code and output showing rows of 66, 99 and 132](https://github.com/user-attachments/assets/d34e119f-6611-46e5-8cea-7454f4a4876e)](./Module_1_worksheet.ipynb)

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
