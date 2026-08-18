✦ NUMBER DIGIT COUNTER ✦

A minimal C program designed to reveal the number of digits hidden inside an integer.

◈ Overview

The Number Digit Counter is a C program that calculates how many digits are present in a number entered by the user. Instead of converting the number into a string, the program uses mathematical operations and a while loop to process the number digit by digit.

✦ How It Works

The program begins by accepting an integer through scanf().

Once the number is received, the while loop repeatedly divides it by 10. Every division removes the last digit of the number, while the count variable increases by 1.

This process continues until the number becomes 0.

Finally, the program prints the value stored in count, which represents the total number of digits.

◇ Logic
Enter Number
     ↓
Divide Number by 10
     ↓
Increase Digit Count
     ↓
Repeat Until Number = 0
     ↓
Display Digit Count

✧ Concepts Used
int variables
scanf() for user input
printf() for output
while loop
Integer division
Counter variables
Basic mathematical logic
⟡ Example
ENTER THIS NUMBER: 58392

Output:
5


The number 58392 contains 5 digits.

✦ Purpose

This program is a clean example of how mathematical operations can be used to solve programming problems without relying on advanced functions or string manipulation.

It is especially useful for understanding loops, counters, integer division, and the basic logic behind processing individual digits of a number.

♢ Built with C

Simple logic • Clean execution • Beginner-friendly fundamentals