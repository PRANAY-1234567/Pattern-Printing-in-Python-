# Python Pattern Programs

## Overview
This project contains two simple Python programs that demonstrate how to create patterns using nested `for` loops.

The first program prints a pyramid star pattern, and the second program prints a number pattern.

## Concepts Used
- **Variables:** Store the number of rows and pattern values.
- **For Loop:** Repeats statements for a specific number of iterations.
- **Nested Loops:** Uses one loop inside another to print rows and columns.
- **Range():** Generates a sequence of numbers for iteration.
- **Print Function:** Displays characters and numbers.
- **End Parameter:** Controls how values are printed on the same line.

---

## 1. Pyramid Star Pattern

### Code

```python
rows = 6

for i in range(rows):
    for j in range(rows-i-1):
        print(" ", end=" ")

    for j in range(2*i+1):
        print("*", end="")

    print()
```

### Output

```text
          *
        ***
      *****
    *******
  *********
***********
```

### How It Works

1. `rows = 6` defines the number of rows.
2. The outer loop controls the number of rows.
3. The first inner loop prints spaces to align the stars.
4. The second inner loop prints stars.
5. `2*i+1` increases the number of stars in each row.
6. `print()` moves the cursor to the next line.

---

## 2. Number Pattern

### Code

```python
rows = 4
num = 1

for i in range(1, rows+1):
    for j in range(1, i+1):
        print(num, end=" ")

    num += 1
    print()
```

### Output

```text
1
2 2
3 3 3
4 4 4 4
```

### How It Works

1. `rows = 4` defines the number of rows.
2. `num = 1` initializes the starting number.
3. The outer loop controls the rows.
4. The inner loop prints the current number based on the row number.
5. `num += 1` increases the number after each row.
6. `print()` moves the cursor to the next line.

---

## Time and Space Complexity

| Program | Time Complexity | Space Complexity |
|---|---|---|
| Pyramid Star Pattern | O(n²) | O(1) |
| Number Pattern | O(n²) | O(1) |

## How to Run

1. Install Python on your system.
2. Save the programs in a file named `patterns.py`.
3. Open the terminal in the project folder.
4. Run the command:

```bash
python patterns.py
```

## Key Learning

These programs help understand nested loops, iteration, pattern printing, loop conditions, and number sequences in Python.
