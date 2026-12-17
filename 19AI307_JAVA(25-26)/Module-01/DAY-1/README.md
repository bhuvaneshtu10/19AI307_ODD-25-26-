# Ex.No:1(A) INTRODUCTION TO JAVA PROGRAMMING, DATA TYPES, VARIABLES AND OPERATORS

## QUESTION:
Lovely has mastered printing in Java, and now she wants to learn how arithmetic operators work. She’s curious about how Java can add, subtract, multiply, divide, and find remainders of two numbers.

Write a Java program that:

Accepts two integer numbers from the user.

Demonstrates all 5 arithmetic operations:

Addition (+)

Subtraction (-)

Multiplication (*)

Division (/)

Modulus (%)

Displays the result of each operation in a separate line with a clear message.

## AIM:
To learn java basics, can you teach her the different types of datatypes in java? Write a program that uses all datatypes and print them all.

## ALGORITHM :
1. Start the program.
2. Create an object of the Scanner class to take input from the user.
3. Read the first integer input from the user and store it in variable num1.
4. Read the second integer input from the user and store it in variable num2.
5. Calculate the sum of num1 and num2, and display the result.
6. Calculate the difference (num1 - num2), and display the result.
7. Calculate the product of num1 and num2, and display the result.
8. Calculate the quotient of num1 divided by num2, and display the result.
9. Calculate the remainder of num1 divided by num2, and display the result.
10. Close the Scanner object

## PROGRAM:
 ```
/*
Program to implement variables and Operators using Java
Developed by: Bhuvaneshwaran TU
RegisterNumber: 212224040049

import java.util.Scanner;

public class Main {
   public static void main(String[] args) {
       Scanner sc = new Scanner(System.in);

       byte b = sc.nextByte();
       short s = sc.nextShort();
       int i = sc.nextInt();
       long l = sc.nextLong();
       float f = sc.nextFloat();
       double d = sc.nextDouble();
       boolean bool = sc.nextBoolean();
       char ch = sc.next().charAt(0);
       sc.nextLine(); // consume leftover newline
       String str = sc.nextLine();

       System.out.println("Hey Lovely, let's print all types of data received from user using different data types");
       System.out.println("This is byte datatype " + b);
       System.out.println("This is short datatype " + s);
       System.out.println("This is int datatype " + i);
       System.out.println("This is long datatype " + l);
       System.out.println("This is float datatype " + f);
       System.out.println("This is double datatype " + d);
       System.out.println("This is boolean datatype " + bool);
       System.out.println("This is char datatype " + ch);
       System.out.println("This is string datatype " + str);

       sc.close();
   }
}

*/

```


## OUTPUT:

<img width="1325" height="780" alt="image" src="https://github.com/user-attachments/assets/0e67d421-d851-4e04-a1cd-06d706287aba" />

## RESULT:

Therefore the program has been executed successfully.

