# Python-internship-day-2
This project demonstrates the fundamentals of Python variables, data types, type conversion, and dynamic typing. It helps beginners understand how Python handles data, performs arithmetic operations, manages input, and supports dynamic typing.
It is designed as part of an internship assignment to help beginners understand how Python handles different types of data, performs arithmetic operations, manages input conversions, and allows variables to change type dynamically during runtime.

Python’s dynamic typing and flexibility make it crucial to understand data types and conversions, which are foundational for building larger programs, handling user input, and avoiding runtime errors.

🛠 Tools Used

Python 3.x

VS Code 

🔹 Features

Variable Declaration: int, float, string, boolean

Type Checking: using type()

Arithmetic Operations: addition, multiplication, division

Type Conversion (Casting): string → int/float
Error Handling: handle invalid conversions using try-except

String Concatenation: safely combine strings and numbers

Dynamic Typing: change variable types at runtime

🎯 Key Concepts Covered

Python primitive data types: int, float, string, boolean

Arithmetic operations with numeric types

Type conversion and casting

Handling invalid input with try-except

Dynamic typing in Python

String concatenation with numbers

code:
# datatypes_demo.py

# 1. Declaring variables of different types
age = 25                      # integer
height = 5.7                   # float
name = "Asha"                  # string
is_student = True              # boolean

# 2. Printing type of each variable
print("Type of age:", type(age))
print("Type of height:", type(height))
print("Type of name:", type(name))
print("Type of is_student:", type(is_student))

# 3. Performing arithmetic operations
sum_result = age + 5
product_result = height * 2
division_result = age / 3

print("\nArithmetic Operations:")
print("age + 5 =", sum_result)
print("height * 2 =", product_result)
print("age / 3 =", division_result)

# 4. Type conversion (casting)
num_str = "100"
float_str = "12.34"

# Converting string to integer
try:
    num_int = int(num_str)
    print("\nConverted to int:", num_int, "Type:", type(num_int))
except ValueError:
    print("Invalid integer conversion!")

# Converting string to float
try:
    num_float = float(float_str)
    print("Converted to float:", num_float, "Type:", type(num_float))
except ValueError:
    print("Invalid float conversion!")

# 5. Handling invalid input
invalid_str = "abc"
try:
    int(invalid_str)
except ValueError:
    print("\nError: Cannot convert 'abc' to integer!")

# 6. Concatenating strings and numbers
score = 95
# Proper way: convert number to string before concatenation
message = name + " scored " + str(score) + " marks."
print("\nString Concatenation:", message)

# 7. Demonstrating dynamic typing
dynamic_var = 10          # Initially integer
print("\nInitial dynamic_var:", dynamic_var, type(dynamic_var))

dynamic_var = "Now I'm a string!"  # Reassigned to string
print("After reassignment:", dynamic_var, type(dynamic_var))

dynamic_var = 3.1415      # Reassigned to float
print("Finally reassigned:", dynamic_var, type(dynamic_var))
