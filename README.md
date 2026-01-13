# Module 4 — File Formats and Data I/O

## Module Overview

In this module, you will learn how data moves **into and out of Python**.

You’ll work with common file formats used in real-world analytics projects and practise reading, writing, and combining datasets in a **reproducible and memory-aware way**. You’ll also begin using **NumPy** for efficient numerical computing, applying vectorised operations to improve performance when working with array-based data.

These skills are essential for building reliable, scalable data analysis workflows.

---

## Learning Objectives

By the end of this module, you will be able to:

- Load and save data using common file formats such as CSV, JSON, and NumPy arrays
- Use NumPy arrays for numerical computation and vectorised operations
- Compare Python lists and NumPy arrays for performance and use cases
- Combine file-based data loading with efficient numerical processing
- Apply best practices for reproducible data input/output workflows

---

## Session Breakdown

| Segment | Topic | Duration (minutes) |
|-------|------|--------------------|
| 1 | Understanding Data I/O and File Formats | 25 |
| 2 | Working with CSV and JSON Data | 30 |
| 3 | Introduction to NumPy Arrays | 30 |
| 4 | Vectorised Operations and Performance | 25 |
| 5 | Lab: Loading and Processing Data with NumPy | 40 |
| 6 | Wrap-Up and Reflection | 10 |

---

## 1. Understanding Data I/O and File Formats

Data analysis begins with **reading data from files** and ends with **writing results back to disk**.

Common file formats you’ll encounter include:

- **CSV** — simple, tabular data
- **JSON** — structured, nested data
- **NumPy binary formats** — efficient storage for numerical arrays

Choosing the right format depends on:
- Data size
- Structure
- Performance requirements
- Reproducibility needs

---

## 2. Working with CSV and JSON Data

Python provides multiple ways to read and write structured data.

### Reading a CSV file
```python
import csv

with open("data.csv", newline="") as file:
    reader = csv.reader(file)
    for row in reader:
        print(row)

