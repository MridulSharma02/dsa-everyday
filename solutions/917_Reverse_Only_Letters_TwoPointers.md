<div align="center">

# 👆 917. Reverse Only Letters

*Pushed on December 06, 2026 · Problem #180 in my journey*

</div>

---

## 📊 Problem Info

| 🏷️ Field             | 📋 Details                |
|----------------------|---------------------------|
| **Difficulty**       | 🟢 Easy |
| **Topic**            | 👆 Two Pointers   |
| **Time Complexity**  | ⏱️ `O(n)`             |
| **Space Complexity** | 🧠 `O(1)`            |
| **Acceptance Rate**  | ✅ 69.4%              |
| **Language**         | 🔠 C++         |

**Tags:** `Two Pointers` `String`

---

## 🧩 Problem Description

Given a string `s`, reverse the string according to the following rules:



	- All the characters that are not English letters remain in the same position.
	- All the English letters (lowercase or uppercase) should be reversed.


Return `s`* after reversing it*.


 

<strong class="example">Example 1:**

**Input:** s = "ab-cd"
**Output:** "dc-ba"
<strong class="example">Example 2:**

**Input:** s = "a-bC-dEf-ghIj"
**Output:** "j-Ih-gfE-dCba"
<strong class="example">Example 3:**

**Input:** s = "Test1ng-Leet=code-Q!"
**Output:** "Qedo1ct-eeLg=ntse-T!"

 

**Constraints:**



	- `1 <= s.length <= 100`
	- `s` consists of characters with ASCII values in the range `[33, 122]`.
	- `s` does not contain `&#39;\&quot;&#39;` or `&#39;\\&#39;`.

---

## 🪄 Hints
> 💡 This problem is exactly like reversing a normal string except that there are certain characters that we have to simply skip. That should be easy enough to do if you know how to reverse a string using the two-pointer approach.

## 💻 My Solution

```cpp
class Solution {
public:
    string reverseOnlyLetters(string s) {
        int left = 0;
        int right=s.size()-1;
        while (left<right){
            if (!isalpha(s[left])){
                left++;
            }
            else if (!isalpha(s[right])){
                right--;
            }
            else {
                swap(s[left],s[right]);
                left++;
                right--;
            }
        }

        return s;
    }
};

```

---

## 🧪 Sample Test Case

```
"ab-cd"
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
