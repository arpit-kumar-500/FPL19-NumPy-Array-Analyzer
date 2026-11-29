
# FPL19 – NumPy Array Analyzer

## Overview
A Python program that uses NumPy to analyze an array of integers. It performs basic statistical operations, array slicing, and vectorized arithmetic operations.

## Features
- Creates a NumPy array from user input.
- Calculates the maximum and minimum values.
- Calculates the mean with exactly two decimal places.
- Extracts elements at indices 1, 3, 5, and so on using slicing.
- Adds 5 to every array element using vectorized operations.

## Technologies Used
- Python 3
- NumPy

## Installation

Install NumPy using pip:

```bash
pip install numpy
```

## How to Run

Clone the repository:

```bash
git clone https://github.com/arpit-kumar-500/FPL19-NumPy-Array-Analyzer.git
```

Navigate to the project directory:

```bash
cd FPL19-NumPy-Array-Analyzer
```

Run the program:

```bash
python numpy_array_analyzer.py
```

## Sample Input/Output

### Sample 1: Positive Numbers

**Input**
```text
5
10 20 30 40 50
```

**Output**
```text
Maximum: 50
Minimum: 10
Mean: 30.00
Elements at indices 1, 3, 5, ...: [20 40]
Array after adding 5: [15 25 35 45 55]
```

### Sample 2: Small Array

**Input**
```text
4
1 2 3 4
```

**Output**
```text
Maximum: 4
Minimum: 1
Mean: 2.50
Elements at indices 1, 3, 5, ...: [2 4]
Array after adding 5: [6 7 8 9]
```

### Sample 3: Negative Numbers and Zero

**Input**
```text
6
-10 0 5 -3 8 2
```

**Output**
```text
Maximum: 8
Minimum: -10
Mean: 0.33
Elements at indices 1, 3, 5, ...: [ 0 -3  2]
Array after adding 5: [-5  5 10  2 13  7]
```

## Project Structure

```text
FPL19-NumPy-Array-Analyzer/
│
├── numpy_array_analyzer.py
└── README.md
```

## Concepts Practiced
- NumPy array creation
- Array indexing and slicing
- Statistical operations
- Vectorized arithmetic
- Formatted output
