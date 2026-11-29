# Student Marks Analyzer Using NumPy

A beginner-level Python mini project that analyzes student marks across
five subjects using **NumPy** and visualizes student averages with
**Matplotlib**.

## Project Overview

The notebook stores student roll numbers and marks for five subjects in
a NumPy array. It performs student-wise and subject-wise calculations,
identifies highest and lowest marks, filters students based on their
average, and displays a bar chart of student averages.

## Dataset

The sample dataset contains five students. Each row stores:

-   Student roll number
-   Marks in five subjects

The marks are stored in a NumPy array.

## Features

### 1. Student Marks Dataset

-   Creates a 2D NumPy array containing roll numbers and five subject
    marks.

### 2. Student-wise Analysis

-   Calculates each student's total marks.
-   Calculates each student's average marks.
-   Displays a bar chart of student averages using Matplotlib.

### 3. Subject-wise Analysis

-   Calculates the total marks for each subject.
-   Calculates the average marks for each subject.

### 4. Highest and Lowest Marks

-   Finds the highest and lowest marks for each student.
-   Finds the highest and lowest marks in each subject.

### 5. Student Filtering

-   Uses a Boolean mask to select students whose average is greater than
    50.

## Technologies Used

-   Python
-   NumPy
-   Matplotlib
-   Jupyter Notebook

## Getting Started

Install the required libraries:

``` bash
pip install numpy matplotlib notebook
```

Open the notebook:

``` bash
jupyter notebook studentmark.ipynb
```

Run the notebook cells in order to perform the analysis and generate the
chart.

## Repository Structure

``` text
Student-Marks-Analyzer/
│
├── studentmark.ipynb
└── README.md
```

## Learning Outcomes

-   Creating and working with 2D NumPy arrays
-   Using array slicing to select marks while excluding roll numbers
-   Performing calculations along rows and columns with `sum()`,
    `mean()`, `max()` and `min()`
-   Filtering data using Boolean masks
-   Creating a simple bar chart with Matplotlib

## Note

This is a small practice project using sample student marks. The
filtering condition in the notebook is an average score **greater than
50**; it is not a general pass/fail rule.
