<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/26436c09-3c23-457d-89eb-942a8855bf00" /># 19AI304-Fundamentals-of-C-Programming-2025-Odd-M1
# IAPR-1- Module 1 - FoC
## 1. Implementation of basic C programs using Literals,Consonants, Variables, Data types.
## 2. Implementation of different categories of operators.
# Ex.No:1
  Build a C program to demonstrate the usage of different types of literals: integer, float, character, and string.  
# Date : 
# Aim:
To build a C program that prints integer, float,character, and string literals on the console using the printf() function.
# Algorithm:
### Step 1:
  Start
### Step 2: 
  Include the standard input-output library: #include<stdio.h>.
### Step 3: 
  Inside the main() function, use printf() to display each literal along with its size in bytes using sizeof() :
  
   3.1 Integer literal (e.g., 10) using `%d`
   
   3.2 Float literal (e.g., 3.14) using `%f`
   
   3.3 Character literal (e.g., 'A') using `%c`
   
   3.4 String literal (e.g., "Hello C") using `%s`
   
### Step 4: 
   Stop
# Program:

#include <stdio.h>

int main()
{
    printf("Integer Literal: %d\n", 10);
    printf("Size of Integer: %zu bytes\n", sizeof(10));

    printf("Float Literal: %f\n", 3.14f);
    printf("Size of Float: %zu bytes\n", sizeof(3.14f));

    printf("Character Literal: %c\n", 'A');
    printf("Size of Character: %zu bytes\n", sizeof('A'));

    printf("String Literal: %s\n", "Hello C");
    printf("Size of String: %zu bytes\n", sizeof("Hello C"));

    return 0;
}


# Output:.
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/f6fb1d47-862f-4919-9ef7-c0fbae1d2e5a" />


# Result: 
Thus, the program was implemented and executed successfully, and the required output was obtained

# 19AI304-Fundamentals-of-C-Programming-2025-Odd
# IAPR-1- Module 1 - FoC
# Ex.No:2
  Build a C program to display the value of a macro constant and a constant variable.
# Date : 
# Aim:
  To build a C program that demonstrates the use of macro constants and constant variables.
# Algorithm:
### Step 1:
  Start  
### Step 2: 
  Include the standard input-output library: #include<stdio.h>.
### Step 3: 
  Define a macro constant `PI` with value `3.14159` using `#define`.
### Step 4: 
   Inside `main()`:
   
   4.1 Declare a constant integer variable `DAYS`
   
   4.2 Initialize it with the value `7`
   
### Step 5:  
  Use `printf()` to display the values of `PI` and `DAYS`.     
### Step 6:  
  Stop
# Program:

#include <stdio.h>

#define PI 3.14159

int main()
{
    const int DAYS = 7;

    printf("Value of Macro Constant PI = %f\n", PI);
    printf("Value of Constant Variable DAYS = %d\n", DAYS);

    return 0;
}

# Output:
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/339a53c8-277f-40e0-bce7-66cbc72d96cc" />

# Result: 
Thus, the program was implemented and executed successfully, and the required output was obtained.


# 19AI304-Fundamentals-of-C-Programming-2025-Odd
# IAPR-1- Module 1 - FoC
# Ex.No:3
  Build a C program to demonstrate the use of different data types such as int, float, double, and char, and display their values using printf().
# Date : 
# Aim:
  To build a C program that declares variables of various data types—integer, float, double, and character—initializes them, and prints their values on the screen.
# Algorithm:
### Step 1:
  Start
### Step 2: 
  Include the standard input-output library: #include<stdio.h>.
### Step 3: 
  Inside main(), declare and initialize variables of types int, float, double, and char.
### Step 4: 
   Display their values using printf().
### Step 5:    
   Stop
# Program:

#include <stdio.h>

int main()
{
    int a = 10;
    float b = 3.14f;
    double c = 25.6789;
    char d = 'A';

    printf("Integer value = %d\n", a);
    printf("Float value = %f\n", b);
    printf("Double value = %lf\n", c);
    printf("Character value = %c\n", d);

    return 0;
}

# Output:
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/ee77ce7d-952c-4319-b433-1588c8563a70" />

# Result: 

# 19AI304-Fundamentals-of-C-Programming-2025-Odd
# IAPR-1- Module 1 - FoC
# Ex.No:4
  Build a C program to perform arithmetic and bitwise operations on two integers entered by the user. The program should display: Arithmetic operations: addition, subtraction, multiplication, division, and remainder. Bitwise operations: AND, OR, XOR, left shift, right shift, and NOT.
# Date : 
# Aim:
  To build a C program that takes two integers as input and demonstrates the arithmetic and bitwise operations, displaying the results of each operation.
# Algorithm:
### Step 1:
  Start
### Step 2: 
  Include the standard input-output library: #include<stdio.h>.
### Step 3: 
  Declare two integer variables a and b.
### Step 4: 
   Prompt the user to enter two integers and read the input using scanf().
### Step 5:    
   Perform arithmetic operations on a and b:
   #### Sum (a + b)
   #### Difference (a - b)
   #### Product (a * b)
   #### Quotient (a / b)
   #### Remainder (a % b)
### Step 6: 
  Perform bitwise operations on a and b:
  #### AND (a &amp; b)
  #### OR (a | b)
  #### XOR (a ^ b)
  #### Left shift (a << b)
  #### Right shift (a >> b)
  #### Bitwise NOT of a (~a) and b (~b)
### Step 7:   
  Display the results of all operations using printf().
### Step 8:   
  Stop
# Program:

#include <stdio.h>

int main()
{
    int a, b;

    printf("Enter two integers: ");
    scanf("%d %d", &a, &b);

    // Arithmetic Operations
    printf("\nArithmetic Operations:\n");
    printf("Addition = %d\n", a + b);
    printf("Subtraction = %d\n", a - b);
    printf("Multiplication = %d\n", a * b);

    if (b != 0)
    {
        printf("Division = %d\n", a / b);
        printf("Remainder = %d\n", a % b);
    }
    else
    {
        printf("Division and Remainder are not possible\n");
    }

    // Bitwise Operations
    printf("\nBitwise Operations:\n");
    printf("AND = %d\n", a & b);
    printf("OR = %d\n", a | b);
    printf("XOR = %d\n", a ^ b);

    if (b >= 0 && b < 32)
    {
        printf("Left Shift = %d\n", a << b);
        printf("Right Shift = %d\n", a >> b);
    }
    else
    {
        printf("Shift operations are not possible\n");
    }

    printf("NOT of a = %d\n", ~a);
    printf("NOT of b = %d\n", ~b);

    return 0;
}

# Output:
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/ca3b5e42-0dc2-4d76-b116-01cc9ffc7ae7" />

# Result: 
Thus, the program was implemented and executed successfully, and the required output was obtained.
