# 🧮 SimpleCalc

## Description
SimpleCalc is a lightweight, zero-dependency calculator module written in Python. It provides a straightforward, object-oriented approach to handling basic arithmetic operations (addition, subtraction, multiplication, and division) while safely managing common edge cases like division by zero.

## Installation
SimpleCalc requires Python 3.6 or higher. Because it utilizes Python's built-in standard library, no external packages or package managers are required. 

To install and use it in your project:

1. Clone the repository to your local machine:
   ```bash
   git clone [https://github.com/example-repo/simplecalc.git](https://github.com/example-repo/simplecalc.git)
   ```
2. Navigate into the project directory:
   ```bash
   cd simplecalc
   ```

## Example Usage
To use SimpleCalc, import the `Calculator` class into your Python script. Instantiate a calculator object, and pass your numerical values directly into the corresponding operation methods (`add`, `subtract`, `multiply`, `divide`). The methods will return the computed result.

## Executable Code Sample
The following is a fully executable, standalone script. It contains the core `Calculator` logic along with a demonstration block. You can copy this exact code, save it as `calculator.py`, and run it in your terminal using `python calculator.py`.

```python
class Calculator:
    """A simple class to perform basic arithmetic operations."""
    
    def add(self, a, b):
        return a + b

    def subtract(self, a, b):
        return a - b

    def multiply(self, a, b):
        return a * b

    def divide(self, a, b):
        if b == 0:
            return "Error: Division by zero is not allowed."
        return a / b

# ==========================================
# Executable Demonstration
# ==========================================
if __name__ == "__main__":
    # 1. Instantiate the calculator
    my_calc = Calculator()
    
    # 2. Execute operations
    print("--- SimpleCalc Output ---")
    print(f"Addition (15 + 5): {my_calc.add(15, 5)}")
    print(f"Subtraction (20 - 8): {my_calc.subtract(20, 8)}")
    print(f"Multiplication (4 * 6): {my_calc.multiply(4, 6)}")
    print(f"Division (100 / 4): {my_calc.divide(100, 4)}")
    
    # 3. Handle edge cases
    print(f"Division by Zero test (10 / 0): {my_calc.divide(10, 0)}")
```
