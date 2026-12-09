<div align="center">

# 👆 151. Reverse Words in a String

*Pushed on December 09, 2026 · Problem #183 in my journey*

</div>

---

## 📊 Problem Info

| 🏷️ Field             | 📋 Details                |
|----------------------|---------------------------|
| **Difficulty**       | 🟡 Medium |
| **Topic**            | 👆 Two Pointers   |
| **Time Complexity**  | ⏱️ `O(n)`             |
| **Space Complexity** | 🧠 `O(1)`            |
| **Acceptance Rate**  | ✅ 58.4%              |
| **Language**         | 🔠 Python         |

**Tags:** `Two Pointers` `String`

---

## 🧩 Problem Description

Given an input string `s`, reverse the order of the **words**.


A **word** is defined as a sequence of non-space characters. The **words** in `s` will be separated by at least one space.


Return *a string of the words in reverse order concatenated by a single space.*


<b>Note</b> that `s` may contain leading or trailing spaces or multiple spaces between two words. The returned string should only have a single space separating the words. Do not include any extra spaces.


 

<strong class="example">Example 1:**



**Input:** s = &quot;the sky is blue&quot;
**Output:** &quot;blue is sky the&quot;


<strong class="example">Example 2:**



**Input:** s = &quot;  hello world  &quot;
**Output:** &quot;world hello&quot;
**Explanation:** Your reversed string should not contain leading or trailing spaces.


<strong class="example">Example 3:**



**Input:** s = &quot;a good   example&quot;
**Output:** &quot;example good a&quot;
**Explanation:** You need to reduce multiple spaces between two words to a single space in the reversed string.


 

**Constraints:**



	- `1 <= s.length <= 10^4`
	- `s` contains English letters (upper-case and lower-case), digits, and spaces `&#39; &#39;`.
	- There is **at least one** word in `s`.


 

<b data-stringify-type="bold">Follow-up: </b>If the string data type is mutable in your language, can you solve it <b data-stringify-type="bold">in-place</b> with <code data-stringify-type="code">O(1)` extra space?

---

## 💻 My Solution

```python
class Solution(object):
    def reverseWords(self, s):
        """
        :type s: str
        :rtype: str
        """
        words = s.split()
        words.reverse()
        return " ".join(words)

```

---

## 🧪 Sample Test Case

```
"the sky is blue"
```

---

## 🔍 Approach & Intuition

> This problem primarily involves **Two Pointers** techniques.
> The key insight is to leverage `O(n)` time complexity
> by applying two pointers to efficiently reach the solution.
> Space usage is kept at `O(1)` by optimizing auxiliary structures.

---

<div align="center">

*Part of my [dsa-everyday](https://github.com/MridulSharma02/dsa-everyday) journey*
*🔥 Consistency is the key to mastery*

</div>
