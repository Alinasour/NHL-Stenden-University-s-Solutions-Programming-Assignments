# Debugging Exercises in Python, NumPy, Data Visualization, and GANs

This repository contains a collection of debugging exercises focused on identifying, analyzing, and fixing common programming mistakes in Python and machine learning workflows.

The exercises cover topics such as:

- Python data structures
- NumPy array manipulation
- CSV file handling
- Data visualization with Matplotlib
- Deep Learning debugging with PyTorch
- Generative Adversarial Networks (GANs)

The goal of this project is not only to fix bugs, but also to understand the underlying causes behind them.

---

# Exercises Overview

## Exercise 1 — Debugging Python Sets

### Topic
Python collections and indexing behavior

### Problem
A function attempted to retrieve elements from a `set` using index-based logic.

### Bug
Sets in Python are unordered collections, meaning their iteration order is not guaranteed.

Because of this, using an index counter on a set produces inconsistent results.

### Solution
Replace the `set` with a `list`, which preserves insertion order and supports indexing.

### Concepts Learned
- Difference between `set` and `list`
- Ordered vs unordered collections
- Deterministic indexing

---

## Exercise 2 — Debugging NumPy Coordinate Swapping

### Topic
NumPy array manipulation

### Problem
A function intended to swap x and y coordinates in bounding box arrays.

### Bugs
1. Incorrect column assignment (`coords[:,1]` used twice)
2. In-place overwriting during NumPy assignment

### Solution
- Correct the column mapping
- Use `.copy()` to preserve original values during swapping

### Concepts Learned
- NumPy slicing
- In-place assignment behavior
- Safe array transformations

---

## Exercise 3 — Debugging CSV Plotting

### Topic
CSV processing and Matplotlib visualization

### Problem
A precision-recall curve was plotted incorrectly.

### Bugs
1. Precision and recall axes were swapped
2. CSV values were read as strings instead of floats
3. Extra blank lines in the CSV file caused parsing errors

### Solution
- Correct axis ordering in `plt.plot`
- Convert CSV values to `float`
- Open CSV files using:

```python
open("data_file.csv", "w", newline="")
```

to prevent empty lines.

### Concepts Learned
- CSV file handling in Python
- Matplotlib plotting
- Data type conversion
- Common newline issues in CSV writing

---

## Exercise 4 — Debugging GAN Training

### Topic
PyTorch and Generative Adversarial Networks (GANs)

Based on the GAN tutorial from Real Python:

https://realpython.com/generative-adversarial-networks/

### Problem
Changing the batch size from `32` to `64` caused a tensor size mismatch error during training.

### Structural Bug
The code created labels using the fixed `batch_size` value instead of the actual batch size of the current iteration.

This caused mismatched tensor shapes for the final batch.

### Solution

```python
current_batch_size = real_samples.size(0)
```

instead of the fixed `batch_size`.

### Cosmetic Bug
Generated images were displayed using:

```python
if n == batch_size - 1:
```

However, `n` is the batch index, not the image count.

### Solution

```python
if n == len(train_loader) - 1:
```

### Concepts Learned
- Dynamic batch handling in PyTorch
- Tensor shape consistency
- GAN training loops
- Structural vs cosmetic bugs

---

# Technologies Used

- Python
- NumPy
- Matplotlib
- CSV
- PyTorch
- Jupyter Notebook

---

# Purpose of This Repository

This repository was created as a hands-on debugging practice project.

The focus is on:
- Understanding why bugs happen
- Learning debugging strategies
- Improving problem-solving skills
- Developing deeper understanding of Python and machine learning workflows

---

# Author

Created by Ali Rasouli
