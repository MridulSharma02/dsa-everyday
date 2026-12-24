<div align="center">

# 🔤 214. Shortest Palindrome

*Pushed on December 24, 2026 · Problem #199 in my journey*

</div>

---

## 📊 Problem Info

| 🏷️ Field             | 📋 Details                |
|----------------------|---------------------------|
| **Difficulty**       | 🔴 Hard |
| **Topic**            | 🔤 String   |
| **Time Complexity**  | ⏱️ `O(n)`             |
| **Space Complexity** | 🧠 `O(1)`            |
| **Acceptance Rate**  | ✅ 43.6%              |
| **Language**         | 🔠 C++         |

**Tags:** `String` `Rolling Hash` `String Matching` `Hash Function` `Manacher` `Z Algorithm` `Knuth–Morris–Pratt Algorithm`

---

## 🧩 Problem Description

You are given a string `s`. You can convert `s` to a <span data-keyword="palindrome-string">palindrome</span> by adding characters in front of it.


Return *the shortest palindrome you can find by performing this transformation*.


 

<strong class="example">Example 1:**

**Input:** s = "aacecaaa"
**Output:** "aaacecaaa"
<strong class="example">Example 2:**

**Input:** s = "abcd"
**Output:** "dcbabcd"

 

**Constraints:**



	- `0 <= s.length <= 5 * 10^4`
	- `s` consists of lowercase English letters only.

---

## 💻 My Solution

```cpp
class Solution {
public:
    string shortestPalindrome(string s) {
        string rev=s;
        reverse(rev.begin(),rev.end());
        string t=s+"#"+rev;
        vector<int> lps(t.size(),0);

        for(int i=1;i<t.size();i++){
            int j=lps[i-1];
            while(j>0 && t[i]!=t[j])
                j=lps[j-1];

            if(t[i]==t[j]) j++;
            lps[i]=j;
        }

        return rev.substr(0,s.size()-lps.back())+s;
    }
};

```

---

## 🧪 Sample Test Case

```
"aacecaaa"
```

---

## 🔍 Approach & Intuition

> This problem primarily involves **String** techniques.
> The key insight is to leverage `O(n)` time complexity
> by applying string to efficiently reach the solution.
> Space usage is kept at `O(1)` by optimizing auxiliary structures.

---

<div align="center">

*Part of my [dsa-everyday](https://github.com/MridulSharma02/dsa-everyday) journey*
*🔥 Consistency is the key to mastery*

</div>
