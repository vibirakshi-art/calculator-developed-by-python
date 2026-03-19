# 🧮 Simple Calculator using Python

## 📌 Project Description

This is a simple calculator program written in Python that performs basic arithmetic operations such as:

* Addition
* Subtraction
* Multiplication
* Division

The program uses functions and conditional statements to process user input and display results.

---

## 🚀 Features

* Perform 4 basic operations
* Easy-to-use command-line interface
* Uses Python functions for clean code structure
* Beginner-friendly project

---

## 🛠️ Technologies Used

* Python
* Command Line Interface (CLI)

---

## 📂 Project Structure

```
calculator.py
README.md
```

---

## ▶️ How to Run the Program

1. Install Python (if not already installed)
2. Copy the code into a file named `calculator.py`
3. Open terminal or command prompt
4. Run the program:

```
python calculator.py
```

---

## 💻 Program Code

```python
def add(x, y):
   return x + y

def subtract(x, y):
   return x - y

def multiply(x, y):
   return x * y

def divide(x, y):
   return x / y

print("Select operation.")
print("1.Add")
print("2.Subtract")
print("3.Multiply")
print("4.Divide")

choice = input("Enter choice(1/2/3/4):")

num1 = int(input("Enter first number: "))
num2 = int(input("Enter second number: "))

if choice == '1':
   print(num1, "+", num2, "=", add(num1, num2))

elif choice == '2':
   print(num1, "-", num2, "=", subtract(num1, num2))

elif choice == '3':
   print(num1, "*", num2, "=", multiply(num1, num2))

elif choice == '4':
   print(num1, "/", num2, "=", divide(num1, num2))

else:
   print("Invalid input")
```

---

## 📊 Example Output

```
Select operation.
1.Add
2.Subtr
```
