## Loops in Python: Palindrome Number Checker

## 🎯 Aim
To write a Python program that checks whether a given number is a **palindrome** using loops.

## 🧠 Algorithm
1. Get input from the user and assign it to a variable `num`.
2. Assign the value of `num` to a temporary variable `temp`.
3. Initialize a variable `rev` to 0 (used to store the reversed number).
4. Use a `while` loop to reverse the digits:
   - While `temp > 0`:
     - `rev = (10 * rev) + temp % 10`
     - `temp = temp // 10`
5. After the loop, compare `rev` with `num`:
   - If equal, print that the number is a palindrome.
   - Else, print that it is not a palindrome.

## 🧾 Program

<img width="812" height="312" alt="image" src="https://github.com/user-attachments/assets/f35413ae-59e8-4efa-b81e-026086c7ed8d" />

## Output
<img width="846" height="205" alt="image" src="https://github.com/user-attachments/assets/8a57a2a6-af1a-4eed-91ae-62a6e215ff3a" />

## Result

Expected output is achieved
