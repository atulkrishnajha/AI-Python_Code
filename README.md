# AI-Python_Code
Pandas DataFrames
1. What You'll Learn in This Section
In this lesson, you'll learn to:

Create a Pandas DataFrame from a Python dictionary of lists and explain how it differs from a plain NumPy array
Read and write CSV files using pd.read_csv() and df.to_csv(), handling file paths correctly
Inspect and access data in a DataFrame using head(), tail(), info(), describe(), column selection, and .loc
Filter rows using Boolean conditions and identify missing values with isnull() and .sum()
2. Detailed Explanation
What Pandas is and how it relates to NumPy
Pandas is a Python library that stores and manipulates data in a tabular, structured format — the same layout you'd see in a spreadsheet or a CSV file.

Why it matters

NumPy excels at single-column numeric work, but real-world data is messier. A student dataset has names, ages, marks, and cities all at once. NumPy can't hold mixed-type tables conveniently. Pandas solves this by combining many NumPy arrays — one per column — into a single DataFrame structure.

Think of it this way: NumPy creates one column at a time; Pandas stitches them together into a complete table. Whole-dataset operations — filtering, cleaning, and preparing data for ML — happen in just a few lines of code.

Pandas is used across industries: database professionals, finance analysts, and ML engineers all rely on it for storing, querying, and transforming tabular data.

Walkthrough

Python lists / dicts
NumPy arrays
(one column each)
Pandas DataFrame
(many columns combined)
Machine learning model
(clean, structured input)
NumPy and Pandas are not alternatives. NumPy is the foundation; Pandas is the larger library built on top. When you import both, you get:

import pandas as pd
import numpy as np
Pandas is conventionally aliased as pd and NumPy as np to avoid retyping the full names.

Python infers data types automatically — you never declare them. This flexibility is what makes Python a scripting language. The syntax reads closer to English than Java or C++, where you must write int[] marks = {35, 45, 50}; to declare even a simple array.

Common mistakes

Treating NumPy and Pandas as alternatives — they are not. NumPy is the foundation that Pandas is built on.
Forgetting the pd or np alias after importing, which causes NameError at runtime.
Creating a DataFrame
A DataFrame is Pandas' core data structure — a two-dimensional table with labeled columns and integer row indices, analogous to a spreadsheet in Python code.

Why it matters

ML algorithms need structured input: multiple features (columns) for multiple instances (rows), all in one object. A DataFrame is exactly that. Like Excel, it stores rows and columns of data. Unlike Excel, every operation is a single line of Python and scales to tens of thousands of rows effortlessly.

Walkthrough

The simplest way to build a DataFrame is to pass a Python dictionary to pd.DataFrame(). Each dictionary key becomes a column name; each corresponding list becomes the column's values.

data = {
    "Name":  ["Student A", "Student B", "Student C"],
    "Age":   [21, 22, 20],
    "Marks": [85, 90, 70]
}
df = pd.DataFrame(data)
print(df)
Output:

        Name  Age  Marks
0  Student A   21     85
1  Student B   22     90
2  Student C   20     70
Pandas automatically adds integer row indices (0, 1, 2, …). String columns are stored as the object dtype; integer columns are stored as int64.

A Python dictionary of lists is like a struct in C++ or Java — multiple fields under one variable. Python infers each field's data type automatically instead of requiring explicit declaration.

Common mistakes

Mismatching list lengths across keys — all lists in the dictionary must have the same number of elements, or Pandas will raise a ValueError.
Forgetting that column names are strings — writing df[Name] instead of df["Name"] raises a NameError.
Reading and writing CSV files
A CSV file (comma-separated values) stores tabular data as plain text. Each row appears on its own line, with commas separating values. It has no visual grid lines — the only cosmetic difference from a spreadsheet.

Why it matters

Datasets rarely live inside a notebook — they live on disk. Pandas can save a DataFrame to a .csv file and load it back. This makes it easy to share, version, and re-use data.

Walkthrough

Two functions handle the round-trip:

# Save a DataFrame to a CSV file
df.to_csv("students.csv", index=False)

# Load a CSV file back into a DataFrame
new_df = pd.read_csv("students.csv")
The index=False argument stops Pandas from writing row indices to the file. Those indices regenerate automatically on read, so writing them causes a duplicate column.

File paths. When both files are in the same folder, use the filename only ("students.csv"). For different folders, supply the full path:

df.to_csv("/Users/username/Desktop/marks/students.csv", index=False)
new_df = pd.read_csv("/Users/username/Desktop/marks/students.csv")
Common mistakes

Writing to one path and reading from a different path — this produces a file-not-found error. Always use the same path for both to_csv and read_csv.
Omitting index=False when saving — the file gets an extra column of row numbers that becomes a spurious column when read back in.
Accessing data in a DataFrame
Once you have a DataFrame, you need to pull out specific columns or rows. Pandas gives you direct, name-based access without looping.

Why it matters

Not all columns in a dataset are useful for every task. A junior data analyst might need only Department and Salary, not Employee. Pandas extracts exactly what you need in one expression.

Walkthrough

Selecting columns:

# Single column — returns a Series (one-dimensional)
df["Name"]

# Multiple columns — returns a DataFrame (two-dimensional)
df[["Name", "Marks"]]

# All column names as a list
df.columns.tolist()
Column names are always strings — write them in quotes. tolist() converts the Pandas Index object returned by df.columns into a plain Python list.

Selecting rows with .loc:

# One row by its index label
df.loc[0]

# A range of rows (both ends are inclusive)
df.loc[0:2]
DataFrame dimensions:

df.shape   # Returns (number_of_rows, number_of_columns), e.g. (3, 3)
Common mistakes

Using df["Name", "Marks"] (single brackets with a tuple) instead of df[["Name", "Marks"]] (double brackets with a list) — the single-bracket form raises a KeyError.
Forgetting that .loc[0:2] is inclusive on both ends, unlike Python's standard slicing where the end is exclusive.
Inspecting a DataFrame
Inspection functions are built-in Pandas methods that let you preview your data and understand its structure without printing the entire table.

Why it matters

Real datasets can have thousands of rows. Printing everything is impractical. These four functions give you a fast, complete picture: shape, data types, missing values, and statistics — all in seconds.

Walkthrough

head() and tail() show the first or last rows of the table:

df.head()    # First 5 rows (default)
df.head(3)   # First 3 rows
df.tail()    # Last 5 rows (default)
df.tail(2)   # Last 2 rows
Both accept an integer argument n to control how many rows are shown.

info() prints a structural summary of the DataFrame:

df.info()
It reports the index range, column count, and per-column: position, name, non-null count, and dtype. It also shows memory usage. This is the fastest way to spot columns with missing values (non-null count < row count).

describe() computes summary statistics for every numeric column:

df.describe()
It skips string/object columns automatically. For each numeric column it returns:

Statistic	Meaning
count	Number of non-null values
mean	Arithmetic mean
std	Standard deviation
min	Minimum value
25%	First quartile — 25% of values fall below this
50%	Median — 50% of values fall below this
75%	Third quartile — 75% of values fall below this
max	Maximum value
For a five-employee salary dataset (45,000 to 72,500), describe() shows mean, min, max, and quartiles in one call. Without it, you'd need a separate call per statistic per column.

Common mistakes

Expecting describe() to include string columns — it only covers numeric columns. Use info() to check dtypes first.
Passing a float to head() or tail() — the argument must be an integer.
Filtering rows with Boolean conditions
Boolean filtering means selecting only the rows where a condition is true, by building a True/False mask and applying it to the DataFrame.

Why it matters

Raw datasets contain irrelevant, corrupt, or incomplete rows — a student marked absent as NaN, an employee from the wrong department. Passing these to an ML algorithm corrupts results. Filtering removes or isolates them before training.

The table you start with is called raw data; the cleaned result is called clean data.

Walkthrough

Filtering works in two steps:

# Step 1 — evaluate a condition; produces a Boolean array
print(df["Marks"] > 80)
# 0  True
# 1  True
# 2  False

# Step 2 — feed the Boolean array back to filter rows
filtered_df = df[df["Marks"] > 80]
print(filtered_df)
Only rows where Marks > 80 appear in filtered_df. The row with Marks = 70 is excluded. All columns for the matching rows are returned.

The same technique works on string columns. For any DataFrame that has a "Department" column, the filter looks like this:

# Keep only rows where Department equals "IT"
it_employees = dept_df[dept_df["Department"] == "IT"]
Only rows whose Department value equals "IT" appear in it_employees; all others are excluded.

This mechanism is the same as NumPy Boolean indexing. Apply a condition to a column → get a Boolean array → feed it back to select matching rows.

Common mistakes

Using = (assignment) instead of == (equality comparison) inside the filter condition — df[df["Dept"] = "IT"] is a syntax error.
Forgetting to reassign the result: df[df["Marks"] > 80] shows the filtered view but does not modify df in place. Store it in a new variable.
Handling missing values
Missing values are unrecorded entries in a dataset. For numeric columns they appear as NaN (np.nan in Python); for string/object columns they appear as None.

Why it matters

Large real-world datasets have gaps. Absent students, users without cities, dropouts removed — all create missing entries. Feeding these to an ML algorithm corrupts results. Find and handle them before training.

Walkthrough

isnull() scans the entire DataFrame and returns a table of the same shape where every cell is True (missing) or False (present):

data = {
    "Name":  ["Student A", None,      "Student C", "Student D"],
    "Marks": [88,           np.nan,   91,            67],
    "City":  ["Delhi",      "Mumbai", None,          "Pune"]
}
df = pd.DataFrame(data)
print(df.isnull())
Output:

    Name  Marks   City
0  False  False  False
1   True   True  False
2  False  False   True
3  False  False  False
isnull() works on both numeric and string columns without extra configuration — Pandas knows which sentinel value to look for in each dtype.

Counting missing values with .sum():

# Missing values per column
print(df.isnull().sum())

# Total missing values across the whole DataFrame
print(df.isnull().sum().sum())
.sum() treats True as 1 and False as 0, so it counts the missing entries in each column. A second .sum() adds those column counts together for a single grand total.

After introducing missing values, info() shows a lower non-null count — for instance, 3 instead of 4 when one value is missing in a 4-row column. describe() automatically excludes NaN from calculations, so statistics reflect only valid rows.

Common mistakes

Using Python's == None or == np.nan to check for missing values — these comparisons are unreliable in Pandas. Always use isnull() instead.
Forgetting the double .sum().sum() for a grand total — a single .sum() returns a per-column Series, not a single number.
Data types in Pandas
Pandas automatically assigns a dtype (data type) to each column based on the values it contains. The three types you will encounter most often are:

object — Pandas' catch-all dtype for string columns, or any column containing a mix of types.
int64 — 64-bit integer, used for whole-number numeric columns.
float64 — 64-bit floating-point, used for decimal numeric columns. Any column that originally contained integers but also has NaN entries will be promoted to float64, because NaN is technically a float in Python.
Why it matters

A column's dtype tells you what operations work on it. You can compute means for numeric columns but not for object columns. describe() and ML algorithms skip object columns automatically. An unexpected object dtype — e.g., numbers stored as strings — is a silent bug that skews analysis.

Walkthrough

df.info()           # Shows dtype for every column
df.dtypes           # Returns a Series of dtypes, one per column
Python never requires explicit type declarations — the interpreter infers them. This flexibility defines a scripting language. Java or C++ require int[] marks = {35, 45, 50}; even for simple arrays; Python accepts marks = [35, 45, 50] and infers types automatically.

Common mistakes

Assuming a numeric-looking column is int64 without checking — CSV files occasionally store numbers as strings, yielding object dtype. Always run df.info() after loading a CSV.
Ignoring the float64 promotion when NaN values are introduced — a column you expect to be all integers may silently become float64 once a missing value is added.
3. Key Takeaways
A Pandas DataFrame is a two-dimensional table built internally on NumPy arrays — it combines multiple columns of different types into one structure, bridging raw data sources and ML-ready input.
Use pd.DataFrame(dict_of_lists) to create a DataFrame, df.to_csv("file.csv", index=False) to save it, and pd.read_csv("file.csv") to load it back — keeping the file path identical for both save and load.
head(), tail(), info(), and describe() are your first-look toolkit: they let you verify structure, dtypes, non-null counts, and summary statistics without printing the whole table.
Boolean filtering — df[df["col"] > value] — is the standard way to select rows matching a condition; it works on both numeric and string columns.
isnull() and .sum() are your missing-value detectors; always inspect for gaps before feeding data to any downstream analysis or model.
Mental model: Think of a Pandas DataFrame as a smart spreadsheet inside Python. Each column is a NumPy array; each row is a data point. Every operation is one line of code, not a formula chain.
