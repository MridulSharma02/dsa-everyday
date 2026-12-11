<div align="center">

# 🗂️ 13. Roman to Integer

*Pushed on December 11, 2026 · Problem #185 in my journey*

</div>

---

## 📊 Problem Info

| 🏷️ Field             | 📋 Details                |
|----------------------|---------------------------|
| **Difficulty**       | 🟢 Easy |
| **Topic**            | 🗂️ Hash Table   |
| **Time Complexity**  | ⏱️ `O(n)`             |
| **Space Complexity** | 🧠 `O(n)`            |
| **Acceptance Rate**  | ✅ 67.4%              |
| **Language**         | 🔠 Python         |

**Tags:** `Hash Table` `Math` `String`

---

## 🧩 Problem Description

Roman numerals are represented by seven different symbols: `I`, `V`, `X`, `L`, `C`, `D` and `M`.



**Symbol**       **Value**
I             1
V             5
X             10
L             50
C             100
D             500
M             1000

For example, `2` is written as `II` in Roman numeral, just two ones added together. `12` is written as `XII`, which is simply `X + II`. The number `27` is written as `XXVII`, which is `XX + V + II`.


Roman numerals are usually written largest to smallest from left to right. However, the numeral for four is not `IIII`. Instead, the number four is written as `IV`. Because the one is before the five we subtract it making four. The same principle applies to the number nine, which is written as `IX`. There are six instances where subtraction is used:



	- `I` can be placed before `V` (5) and `X` (10) to make 4 and 9. 
	- `X` can be placed before `L` (50) and `C` (100) to make 40 and 90. 
	- `C` can be placed before `D` (500) and `M` (1000) to make 400 and 900.


Given a roman numeral, convert it to an integer.


 

<strong class="example">Example 1:**



**Input:** s = &quot;III&quot;
**Output:** 3
**Explanation:** III = 3.


<strong class="example">Example 2:**



**Input:** s = &quot;LVIII&quot;
**Output:** 58
**Explanation:** L = 50, V= 5, III = 3.


<strong class="example">Example 3:**



**Input:** s = &quot;MCMXCIV&quot;
**Output:** 1994
**Explanation:** M = 1000, CM = 900, XC = 90 and IV = 4.


 

**Constraints:**



	- `1 <= s.length <= 15`
	- `s` contains only the characters `(&#39;I&#39;, &#39;V&#39;, &#39;X&#39;, &#39;L&#39;, &#39;C&#39;, &#39;D&#39;, &#39;M&#39;)`.
	- It is **guaranteed** that `s` is a valid roman numeral in the range `[1, 3999]`.

---

## 🪄 Hints
> 💡 Problem is simpler to solve by working the string from back to front and using a map.

## 💻 My Solution

```python
class Solution(object):
    def romanToInt(self, s):
        """
        :type s: str
        :rtype: int
        """
        values = {
            'I': 1,
            'V': 5,
            'X': 10,
            'L': 50,
            'C': 100,
            'D': 500,
            'M': 1000
        }
        
        total = 0
        
        for i in range(len(s)):
            if i + 1 < len(s) and values[s[i]] < values[s[i + 1]]:
                total -= values[s[i]]
            else:
                total += values[s[i]]
        
        return total
       

```

---

## 🧪 Sample Test Case

```
"III"
```

---

## 🔍 Approach & Intuition

> This problem primarily involves **Hash Table** techniques.
> The key insight is to leverage `O(n)` time complexity
> by applying hash table to efficiently reach the solution.
> Space usage is kept at `O(n)` by optimizing auxiliary structures.

---

<div align="center">

*Part of my [dsa-everyday](https://github.com/MridulSharma02/dsa-everyday) journey*
*🔥 Consistency is the key to mastery*

</div>
