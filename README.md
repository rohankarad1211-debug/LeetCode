# Palindrome Number – LeetCode Problem 9

## 📌 Problem Description

Given an integer `x`, return `true` if `x` is a palindrome, and `false` otherwise.

A palindrome number is a number that reads the same forward and backward.

### Examples

**Example 1:**
```text
Input: x = 121
Output: true
Explanation: 121 reads the same from left to right and right to left.
```

**Example 2:**
```text
Input: x = -121
Output: false
Explanation: Negative numbers are not palindromes.
```

**Example 3:**
```text
Input: x = 10
Output: false
Explanation: Reversed number is 01, which is not equal to 10.
```

## 💻 Solution (Java)

```java
class Solution {
    public boolean isPalindrome(int x) {

        if (x < 0) {
            return false;
        }

        int original = x;
        int reverse = 0;

        while (x > 0) {
            int digit = x % 10;

            reverse = reverse * 10 + digit;

            x = x / 10;
        }

        return original == reverse;
    }
}
```

## ⚙️ Approach: Reverse the Number

1. Check whether the number is negative. If yes, return `false`.
2. Store the original number in a variable called `original`.
3. Initialize `reverse = 0`.
4. Extract the last digit using `x % 10`.
5. Add the extracted digit to the reversed number.
6. Remove the last digit using `x / 10`.
7. Repeat until the number becomes zero.
8. Compare the original number with the reversed number.

If both are equal, return `true`; otherwise, return `false`.

## 📊 Complexity Analysis

| Complexity | Value |
|---|---|
| Time Complexity | O(log₁₀ n) |
| Space Complexity | O(1) |

- **Time:** Each digit is processed once.
- **Space:** Only a constant number of variables are used.

## 🧠 Concepts Used

- Java Programming
- While Loop
- If-Else Conditions
- Modulus Operator (`%`)
- Division Operator (`/`)
- Number Reversal
- Basic Mathematics

## 🎯 LeetCode Information

- **Platform:** LeetCode
- **Problem Number:** 9
- **Problem Name:** Palindrome Number
- **Difficulty:** Easy
- **Language:** Java

## 👨‍💻 Author

Rohan Uttam Karad

---

⭐ If you find this solution helpful, consider giving this repository a star!
