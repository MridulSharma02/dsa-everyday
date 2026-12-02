<div align="center">

# 🔢 7. Reverse Integer

*Pushed on December 02, 2026 · Problem #177 in my journey*

</div>

---

## 📊 Problem Info

| 🏷️ Field             | 📋 Details                |
|----------------------|---------------------------|
| **Difficulty**       | 🟡 Medium |
| **Topic**            | 🔢 Math   |
| **Time Complexity**  | ⏱️ `O(√n)`             |
| **Space Complexity** | 🧠 `O(1)`            |
| **Acceptance Rate**  | ✅ 32.8%              |
| **Language**         | 🔠 Python         |

**Tags:** `Math`

---

## 🧩 Problem Description

Given a signed 32-bit integer `x`, return `x`* with its digits reversed*. If reversing `x` causes the value to go outside the signed 32-bit integer range `[-2^31, 2^31 - 1]`, then return `0`.


**Assume the environment does not allow you to store 64-bit integers (signed or unsigned).**


 

<strong class="example">Example 1:**



**Input:** x = 123
**Output:** 321


<strong class="example">Example 2:**



**Input:** x = -123
**Output:** -321


<strong class="example">Example 3:**



**Input:** x = 120
**Output:** 21


 

**Constraints:**



	- `-2^31 <= x <= 2^31 - 1`

---

## 💻 My Solution

```python
class Solution(object):
    def reverse(self, x):
        """
        :type x: int
        :rtype: int
        """
        INT_MAX = 2147483647
        INT_MIN = -2147483648
        sign = -1 if x < 0 else 1
        x = abs(x)
        rev = 0
        while x != 0:
            digit = x % 10
            x //= 10
            if rev > INT_MAX // 10 or (rev == INT_MAX // 10 and digit > 7):
                return 0
            
            rev = rev * 10 + digit
        
        return sign * rev


```

---

## 🧪 Sample Test Case

```
123
```

---

## 🔍 Approach & Intuition

> This problem primarily involves **Math** techniques.
> The key insight is to leverage `O(√n)` time complexity
> by applying math to efficiently reach the solution.
> Space usage is kept at `O(1)` by optimizing auxiliary structures.

---

<div align="center">

*Part of my [dsa-everyday](https://github.com/MridulSharma02/dsa-everyday) journey*
*🔥 Consistency is the key to mastery*

</div>
