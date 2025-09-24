# python---calculator-
A Simple Calculator built with python# calculator.py - Simple calculator program
def add(x, y):
    return x + y

def subtract(x, y):
    return x - y

def multiply(x, y):
    return x * y

def divide(x, y):
    if y == 0:
        return "Error: Division by zero"
    return x / y

def main():
    print("=== Mobile Python Calculator ===")
    
    while True:
        print("\nOperations: +, -, *, /")
        print("Type 'quit' to exit")
        
        num1 = input("First number: ")
        if num1.lower() == 'quit':
            break
            
        operator = input("Operator: ")
        if operator.lower() == 'quit':
            break
            
        num2 = input("Second number: ")
        if num2.lower() == 'quit':
            break
        
        try:
            num1 = float(num1)
            num2 = float(num2)
            
            if operator == '+':
                result = add(num1, num2)
            elif operator == '-':
                result = subtract(num1, num2)
            elif operator == '*':
                result = multiply(num1, num2)
            elif operator == '/':
                result = divide(num1, num2)
            else:
                print("Invalid operator!")
                continue
                
            print(f"Result: {result}")
            
        except ValueError:
            print("Please enter valid numbers!")
        except Exception as e:
            print(f"Error: {e}")

if __name__ == "__main__":
    main()
