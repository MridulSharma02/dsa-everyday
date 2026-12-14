<div align="center">

# 🔤 796. Rotate String

*Pushed on December 14, 2026 · Problem #188 in my journey*

</div>

---

## 📊 Problem Info

| 🏷️ Field             | 📋 Details                |
|----------------------|---------------------------|
| **Difficulty**       | 🟢 Easy |
| **Topic**            | 🔤 String   |
| **Time Complexity**  | ⏱️ `O(n)`             |
| **Space Complexity** | 🧠 `O(1)`            |
| **Acceptance Rate**  | ✅ 66.6%              |
| **Language**         | 🔠 C++         |

**Tags:** `String` `String Matching`

---

## 🧩 Problem Description

Given two strings `s` and `goal`, return `true` *if and only if* `s` *can become* `goal` *after some number of **shifts** on* `s`.


A **shift** on `s` consists of moving the leftmost character of `s` to the rightmost position.



	- For example, if `s = &quot;abcde&quot;`, then it will be `&quot;bcdea&quot;` after one shift.


 

<strong class="example">Example 1:**


<div class="example-block">
**Input:** <span class="example-io">s = &quot;abcde&quot;, goal = &quot;cdeab&quot;</span>


**Output:** <span class="example-io">true</span>


**Explanation:**


Rotating `s` to the left by 2 positions moves `&quot;ab&quot;` to the end, resulting in `&quot;cdeab&quot;`, which is equal to `goal`.

</div>

<strong class="example">Example 2:**


<div class="example-block">
**Input:** <span class="example-io">s = &quot;abcde&quot;, goal = &quot;abced&quot;</span>


**Output:** <span class="example-io">false</span>


**Explanation:**


No sequence of rotations of `s` can produce `&quot;abced&quot;`. The characters appear in a different relative order, so `goal` is not a rotation of `s`.

</div>

 

**Constraints:**



	- `1 <= s.length, goal.length <= 100`
	- `s` and `goal` consist of lowercase English letters.

---

## 💻 My Solution

```cpp
// brute force
// class Solution {
// public:
//     bool rotateString(string s, string goal) {
//         if(s.size()!=goal.size()){
//             return false;
//         }
//         for(int i=0;i<s.size();i++){
//             if(s==goal)
//                 return true;
//             char first=s[0];
//             s.erase(s.begin());
//             s.push_back(first);
//         }
//         return false;
//     }
// };

// manual routing
class Solution {
public:
    bool rotateString(string s, string goal) {
        if(s.size()!=goal.size()){
            return false;
        }
        int n=s.size();
        for(int shift=0;shift<n;shift++){
            bool same=true;
            for(int i=0;i<n;i++){
                if(s[(i+shift)%n]!=goal[i]){
                    same=false;
                    break;
                }
            }
            if(same)
                return true;
        }
        return false;
    }
};

```

---

## 🧪 Sample Test Case

```
"abcde"
"cdeab"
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
