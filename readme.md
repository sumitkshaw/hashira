# Polynomial Secret Finder 🔍

A Java solution to find the secret constant term from polynomial roots encoded in various number bases using Lagrange interpolation.

## 🎯 Problem Statement

Given JSON files containing polynomial roots with values encoded in different bases:
- Parse the JSON input with roots in various number bases (2, 4, 6, 8, 10, 12, 15, 16, etc.)
- Decode the y-values from their given bases
- Use Lagrange interpolation to find the secret constant term `c` of the polynomial
- `n` represents the number of roots provided
- `k` represents the minimum roots needed (k = m + 1 where m is the polynomial degree)

## 🧠 Approach

### 1. JSON Parsing 📄
- Read and parse the JSON file using org.json library
- Extract `n` (number of roots) and `k` (minimum roots required) values
- Iterate through all root entries excluding the "keys" object

### 2. Base Conversion 🔄
- For each root: `x` = the integer key, `y` = value decoded from given base
- Use Java's `BigInteger(string, base)` constructor to handle conversion
- Supports all bases from 2 to 36 (handles alphanumeric characters)

### 3. Lagrange Interpolation 🧮
- Implement the formula: c = Σ [y_i × Π (x_j ÷ (x_j - x_i))] for j ≠ i, evaluated at x=0

### 🔄 Switching Test Cases
Simply rename your JSON files:

For test case 1: testcase1.json → input.json

For test case 2: testcase2.json → input.json

### Test Case 1 (testcase1.json)
The secret c is: 10

### Test Case 2 (testcase2.json)
The secret c is: 12345678901234567890