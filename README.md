# SIM_LAB_Sadi_20

Objectives:

Perform scalar and array operations with trigonometric functions
Apply mathematical operations on 2×2 and 2×3 matrices
Implement vector functions on float-valued matrices
Explore statistical operations (max/min, mean, median, standard deviation, etc.)

📁 File Structure
text
sadi_20.ipynb
Section 1: Scalar & Array Operations
Section 2: 2×2 Matrix Calculations
Section 3: 3×2 Matrix Operations
Section 4: Vector Functions on 2×3 Matrix

Dependencies:

NumPy: Numerical computing library
SymPy: Symbolic mathematics library (imported but not used)
Matplotlib: Plotting library (imported but not used)
Seaborn: Statistical data visualization (imported but not used)

Key Operations Demonstrated:

1. Trigonometric Functions
sin(), cos(), tan()

Inverse functions: arcsin(), arccos(), arctan() (with proper clipping)

2. Elementary Mathematical Functions
Exponential: exp()
Logarithm: log()
Square root: sqrt()
Absolute value: abs()

3. Rounding Operations:
   
round(), floor(), ceil()
Remainder calculation: remainder()

4. Statistical Operations:

Maximum/Minimum values with indices
Sorting (ascending/descending, per axis)
Summation and product calculations
Mean, median, standard deviation
Shape and size analysis
Example Code Highlights
Scalar Operations with Array
python
scalar = 3.7
arr = np.array([20,30,40,50,60,70])
sin_values = np.sin(arr)
cos_values = np.cos(arr)
Matrix Statistical Analysis

# 2×3 matrix operations
matrix_2x3 = np.array([[10, 20, 30], [50, 60, 70]])
max_values_row = np.max(matrix_2x3, axis=1)  # Max per row
sum_cols = np.sum(matrix_2x3, axis=0)        # Sum per column
Float Matrix Operations
python
float_matrix = np.array([[1.5, 2.8, 3.2], [4.1, 5.7, 6.3]])
sorted_overall_desc = np.sort(float_matrix, axis=None)[::-1]  # Descending sort

Output Examples:

The notebook produces comprehensive outputs showing:
Trigonometric function results
Matrix transformations
Statistical summaries per axis (row-wise, column-wise)
Sorting operations in different configurations

