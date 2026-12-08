<div align="center">

# 👆 345. Reverse Vowels of a String

*Pushed on December 08, 2026 · Problem #182 in my journey*

</div>

---

## 📊 Problem Info

| 🏷️ Field             | 📋 Details                |
|----------------------|---------------------------|
| **Difficulty**       | 🟢 Easy |
| **Topic**            | 👆 Two Pointers   |
| **Time Complexity**  | ⏱️ `O(n)`             |
| **Space Complexity** | 🧠 `O(1)`            |
| **Acceptance Rate**  | ✅ 62.8%              |
| **Language**         | 🔠 Python         |

**Tags:** `Two Pointers` `String`

---

## 🧩 Problem Description

Given a string `s`, reverse only all the vowels in the string and return it.


The vowels are `&#39;a&#39;`, `&#39;e&#39;`, `&#39;i&#39;`, `&#39;o&#39;`, and `&#39;u&#39;`, and they can appear in both lower and upper cases, more than once.


 

<strong class="example">Example 1:**


<div class="example-block">
**Input:** <span class="example-io">s = &quot;IceCreAm&quot;</span>


**Output:** <span class="example-io">&quot;AceCreIm&quot;</span>


**Explanation:**


The vowels in `s` are `[&#39;I&#39;, &#39;e&#39;, &#39;e&#39;, &#39;A&#39;]`. On reversing the vowels, s becomes `&quot;AceCreIm&quot;`.

</div>

<strong class="example">Example 2:**


<div class="example-block">
**Input:** <span class="example-io">s = &quot;leetcode&quot;</span>


**Output:** <span class="example-io">&quot;leotcede&quot;</span>

</div>

 

**Constraints:**



	- `1 <= s.length <= 3 * 10^5`
	- `s` consist of **printable ASCII** characters.

---

## 💻 My Solution

```python
class Solution(object):
    def reverseVowels(self, s):
        """
        :type s: str
        :rtype: str
        """
        a=len(s)
        c=0
        b=[]
        for i in s:
            if i in "AEIOUaeiou":
                c+=1
                b+=[i]
        s=list(s)
        for i in range(a):
            if s[i] in "AEIOUaeiou":
                s[i]=b[c-1]
                c-=1
        return "".join(s)
        

```

---

## 🧪 Sample Test Case

```
"IceCreAm"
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
