<div align="center">

# 🔤 1081. Smallest Subsequence of Distinct Characters

*Pushed on December 29, 2026 · Problem #204 in my journey*

</div>

---

## 📊 Problem Info

| 🏷️ Field             | 📋 Details                |
|----------------------|---------------------------|
| **Difficulty**       | 🟡 Medium |
| **Topic**            | 🔤 String   |
| **Time Complexity**  | ⏱️ `O(n)`             |
| **Space Complexity** | 🧠 `O(1)`            |
| **Acceptance Rate**  | ✅ 70.8%              |
| **Language**         | 🔠 C++         |

**Tags:** `String` `Stack` `Greedy` `Monotonic Stack`

---

## 🧩 Problem Description

Given a string `s`, return *the *<span data-keyword="lexicographically-smaller-string">*lexicographically smallest*</span> <span data-keyword="subsequence-string">*subsequence*</span>* of* `s` *that contains all the distinct characters of* `s` *exactly once*.


 

<strong class="example">Example 1:**



**Input:** s = &quot;bcabc&quot;
**Output:** &quot;abc&quot;


<strong class="example">Example 2:**



**Input:** s = &quot;cbacdcbc&quot;
**Output:** &quot;acdb&quot;


 

**Constraints:**



	- `1 <= s.length <= 1000`
	- `s` consists of lowercase English letters.


 

**Note:** This question is the same as 316: <a href="https://leetcode.com/problems/remove-duplicate-letters/" target="_blank">https://leetcode.com/problems/remove-duplicate-letters/</a>

---

## 🪄 Hints
> 💡 Greedily try to add one missing character. How to check if adding some character will not cause problems ? Use bit-masks to check whether you will be able to complete the sub-sequence if you add the character at some index i.

## 💻 My Solution

```cpp
class Solution {
public:
    string smallestSubsequence(string s) {
        vector<int> last(26);
        for(int i=0;i<s.size();i++)
            last[s[i]-'a']=i;

        vector<bool> used(26,false);
        string st="";
        for(int i=0;i<s.size();i++){
            char c=s[i];
            if(used[c-'a'])
                continue;
            while(!st.empty() &&
                  st.back()>c &&
                  last[st.back()-'a']>i){
                used[st.back()-'a']=false;
                st.pop_back();
            }
            st.push_back(c);
            used[c-'a']=true;
        }

        return st;
    }
};

```

---

## 🧪 Sample Test Case

```
"bcabc"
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
