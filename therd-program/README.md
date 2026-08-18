✦ FIRST + LAST DIGIT SUM ✦

A clean mathematical approach to extracting and combining the first and last digits of an integer.

◈ Overview

This C program calculates the sum of the first digit and the last digit of a number entered by the user. It uses basic arithmetic operations and a while loop to access the required digits without converting the number into a string.

✧ How It Works

First, the program uses the modulus operator % to extract the last digit.

last = num % 10;


The program then repeatedly divides the number by 10 until only its first digit remains.

while(num >= 10)
{
    num = num / 10;
}


At this point, num contains the first digit and last contains the final digit.

The program adds both values and displays the result.

◇ Logic Flow
Enter Number
     ↓
Extract Last Digit
     ↓
Divide Number by 10
     ↓
Keep Dividing Until One Digit Remains
     ↓
Add First Digit + Last Digit
     ↓
Display Result

⟡ Example
ENTER THE NUMBER: 58392

First Digit = 5
Last Digit  = 2

Output:
7

✦ Concepts Used
scanf() and printf()
Integer variables
Modulus operator %
Integer division /
while loop
Digit extraction
Basic arithmetic operations
♢ Built with C

Mathematical logic • Efficient approach • Clean fundamentals