# LAB_NO.3
# Task: Create a function that displays your personal details
def display_details():
    print("Name: Brain Benedect Daquila")
    print("Course: BS Computer Science")
    print("Year: 2nd Year")

# Calling the function
display_details()

# Task: Create a function that accepts your 3 personal details and display after
def show_info(name, age, hobby):
    print(f"Name: {name}")
    print(f"Age: {age}")
    print(f"Hobby: {hobby}")

# Calling the function with arguments
show_info("Brain", 21, "Watching Youtube")

# Task: Create a function that performs arithmetic operations and returns the result
def multiply_numbers(a, b):
    return a * b

# Capturing the returned value
result = multiply_numbers(10, 5)
print(f"The product is: {result}")

# Task: Create a function that computes the average of three numbers
def compute_average():
    n1 = float(input("Enter first number: "))
    n2 = float(input("Enter second number: "))
    n3 = float(input("Enter third number: "))
    avg = (n1 + n2 + n3) / 3
    print(f"The average is: {avg:.2f}")

compute_average()

# Task: Create functions for basic operations
def add(x, y): return x + y
def subtract(x, y): return x - y
def multiply(x, y): return x * y
def divide(x, y): return x / y if y != 0 else "Error: Division by zero"

# Example usage
print("Addition:", add(10, 5))
print("Division:", divide(10, 2))


