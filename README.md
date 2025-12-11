# mathematical-operations

# Taking input from the user
a = int(input("Enter 1st number: "))
b = int(input("Enter 2nd number: "))
c = input("Enter the operation (+, -, /, *): ")

# Performing the operation and printing the result
print("The result is: ", end='')

if c == '+':
    print(a + b)
elif c == '-':
    print(a - b)
elif c == '*':
    print(a * b)
elif c == '/':
    if b == 0:
        print("Error: Division by zero")
    else:
        print(a / b)
else:
    print("Error: Wrong operator entered")
    OUTPUT:
    Enter 1st number: 12
Enter 2nd number: 32
Enter the operation (+, -, /, *): +
The result is: 44


