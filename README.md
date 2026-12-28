# Sign-and-parity-classifier
# Sign and parity classifier

## Problem
I needed a working program that classifies an integer's sign (handling zero separately) and parity (even or odd), plus an exact error message with its line number and how I fixed it. Note that the slide asks for C++, Java, or C#, whereas the code provided is in C.

## What I built
A C program that reads an integer `n`, checks whether it is negative, positive, or zero, and appends whether it is even or odd.

## How it works
1. Read `n` using `scanf("%d", &n)`.
2. Print `n is negative` if `n < 0`, `n is positive` if `n > 0`, or `n is 0` otherwise.
3. Check `n % 2 == 0` and print ` and even` or ` and odd`.

## How I tested it
Tested with `-7` (`n is negative and odd`), `0` (`n is 0 and even`), and `10` (`n is positive and even`).

## What I learned
Handling `0` in its own branch prevents misclassifying it as negative, and parity still applies to `0` and negative integers.

## Limitations
The snippet is written in C rather than C++, Java, or C# as requested on the slide, and it does not validate non-integer input.

Error message: main.c:10:4: error: expected ';' before '}' token
Fix: Add the missing semicolon at the end of the statement on line 9.
