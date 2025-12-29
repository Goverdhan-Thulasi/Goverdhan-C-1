# Goverdhan-C-1
Goverdhan 25012466 C 1
````md
# 19AI304 – Fundamentals of C Programming  
## Module-1 Experiments (2025 Odd Semester)

This repository contains the implementation of Module-1 experiments for the course 19AI304 – Fundamentals of C Programming.  
All programs are written in C language and executed successfully.

---

## Experiment 1: Data Types in C

### Aim  
To write a C program to demonstrate different data types in C.

### Algorithm  
1. Start  
2. Declare variables of different data types  
3. Print the values  
4. Stop  

### Program  
```c
#include <stdio.h>

int main() {
    int a = 10;
    float b = 5.5;
    char c = 'A';
    double d = 12.3456;

    printf("Integer: %d\n", a);
    printf("Float: %.2f\n", b);
    printf("Character: %c\n", c);
    printf("Double: %.4lf\n", d);

    return 0;
}
````

### Output

```
Integer: 10
Float: 5.50
Character: A
Double: 12.3456
```

### Result

Thus, the program to demonstrate different data types was executed successfully.

---

## Experiment 2: Arithmetic Operations

### Aim

To write a C program to perform arithmetic operations on two numbers.

### Algorithm

1. Start
2. Read two numbers
3. Perform addition, subtraction, multiplication and division
4. Display the result
5. Stop

### Program

```c
#include <stdio.h>

int main() {
    int a, b;

    printf("Enter two numbers: ");
    scanf("%d %d", &a, &b);

    printf("Addition: %d\n", a + b);
    printf("Subtraction: %d\n", a - b);
    printf("Multiplication: %d\n", a * b);
    printf("Division: %d\n", a / b);

    return 0;
}
```

### Output

```
Enter two numbers: 10 5
Addition: 15
Subtraction: 5
Multiplication: 50
Division: 2
```

### Result

Thus, the arithmetic operations were performed successfully.

---

## Experiment 3: Even or Odd

### Aim

To write a C program to check whether a given number is even or odd.

### Algorithm

1. Start
2. Read a number
3. Check modulus with 2
4. Display the result
5. Stop

### Program

```c
#include <stdio.h>

int main() {
    int n;

    printf("Enter a number: ");
    scanf("%d", &n);

    if (n % 2 == 0)
        printf("Even number");
    else
        printf("Odd number");

    return 0;
}
```

### Output

```
Enter a number: 7
Odd number
```

### Result

Thus, the program to check even or odd was executed successfully.

---

## Experiment 4: Largest of Three Numbers

### Aim

To write a C program to find the largest of three numbers.

### Algorithm

1. Start
2. Read three numbers
3. Compare using conditional statements
4. Print the largest number
5. Stop

### Program

```c
#include <stdio.h>

int main() {
    int a, b, c;

    printf("Enter three numbers: ");
    scanf("%d %d %d", &a, &b, &c);

    if (a > b && a > c)
        printf("Largest number: %d", a);
    else if (b > c)
        printf("Largest number: %d", b);
    else
        printf("Largest number: %d", c);

    return 0;
}
```

### Output

```
Enter three numbers: 5 8 3
Largest number: 8
```

### Result

Thus, the program to find the largest of three numbers was executed successfully.

---

## Experiment 5: Vowel or Consonant Using Ternary Operator

### Aim

To write a C program to check whether a given character is a vowel or consonant using the ternary operator.

### Algorithm

1. Start
2. Read a character
3. Check vowel condition
4. Display the result
5. Stop

### Program

```c
#include <stdio.h>

int main() {
    char ch;

    printf("Enter a character: ");
    scanf(" %c", &ch);

    (ch=='a'||ch=='e'||ch=='i'||ch=='o'||ch=='u'||
     ch=='A'||ch=='E'||ch=='I'||ch=='O'||ch=='U') ?
     printf("Vowel") : printf("Consonant");

    return 0;
}
```

### Output

```
Enter a character: a
Vowel
```

### Result

Thus, the program to check vowel or consonant was executed successfully.

---

## Experiment 6: Bitwise Operations

### Aim

To write a C program to perform bitwise operations.

### Program

```c
#include <stdio.h>

int main() {
    int a = 5, b = 3;

    printf("AND: %d\n", a & b);
    printf("OR: %d\n", a | b);
    printf("XOR: %d\n", a ^ b);
    printf("Left Shift: %d\n", a << 1);
    printf("Right Shift: %d\n", a >> 1);

    return 0;
}
```

### Output

```
AND: 1
OR: 7
XOR: 6
Left Shift: 10
Right Shift: 2
```

### Result

Thus, the bitwise operations were executed successfully.

---

## Conclusion

All Module-1 experiments were implemented, executed, and verified successfully.

```
```

