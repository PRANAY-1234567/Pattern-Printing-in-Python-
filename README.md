Pattern Printing in Python 🐍

This repository contains basic Python pattern programs that help beginners understand nested loops, logic building, and output formatting.

📌 Program 1: Number Triangle Pattern
🔢 Description

This program prints a number triangle pattern where:

Each row contains the same number

The number increases with each row

The count of numbers printed equals the row number

🧠 Concept Used

Nested for loops

Incrementing variables

Pattern logic

🧾 Code
rows = 4
num = 1

for i in range(1, rows + 1):
    for j in range(1, i + 1):
        print(num, end=" ")
    num += 1
    print()

📤 Output
1
2 2
3 3 3
4 4 4 4

📌 Program 2: Pyramid Star Pattern
⭐ Description

This program prints a centered pyramid star pattern using:

Spaces for alignment

Stars (*) to form a pyramid shape

🧠 Concept Used

Nested loops

Space management

Pattern symmetry

🧾 Code
rows = 6

for i in range(rows):
    for j in range(rows - i - 1):
        print(" ", end=" ")
    for j in range(2 * i + 1):
        print("*", end="")
    print()

📤 Output
          *
        ***
      *****
    *******
  *********
***********

🎯 Learning Outcomes

Understand nested loop execution

Learn how patterns are built row by row

Improve logical thinking (useful for interviews)

🚀 How to Run

Install Python (version 3.x)

Copy the code into a .py file

Run using:

python filename.py
