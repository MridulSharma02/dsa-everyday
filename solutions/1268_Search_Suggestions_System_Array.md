<div align="center">

# 📦 1268. Search Suggestions System

*Pushed on December 20, 2026 · Problem #195 in my journey*

</div>

---

## 📊 Problem Info

| 🏷️ Field             | 📋 Details                |
|----------------------|---------------------------|
| **Difficulty**       | 🟡 Medium |
| **Topic**            | 📦 Array   |
| **Time Complexity**  | ⏱️ `O(log n)`             |
| **Space Complexity** | 🧠 `O(n)`            |
| **Acceptance Rate**  | ✅ 65.3%              |
| **Language**         | 🔠 C++         |

**Tags:** `Array` `String` `Binary Search` `Trie` `Sorting` `Heap (Priority Queue)`

---

## 🧩 Problem Description

You are given an array of strings `products` and a string `searchWord`.


Design a system that suggests at most three product names from `products` after each character of `searchWord` is typed. Suggested products should have common prefix with `searchWord`. If there are more than three products with a common prefix return the three lexicographically minimums products.


Return *a list of lists of the suggested products after each character of *`searchWord`* is typed*.


 

<strong class="example">Example 1:**



**Input:** products = [&quot;mobile&quot;,&quot;mouse&quot;,&quot;moneypot&quot;,&quot;monitor&quot;,&quot;mousepad&quot;], searchWord = &quot;mouse&quot;
**Output:** [[&quot;mobile&quot;,&quot;moneypot&quot;,&quot;monitor&quot;],[&quot;mobile&quot;,&quot;moneypot&quot;,&quot;monitor&quot;],[&quot;mouse&quot;,&quot;mousepad&quot;],[&quot;mouse&quot;,&quot;mousepad&quot;],[&quot;mouse&quot;,&quot;mousepad&quot;]]
**Explanation:** products sorted lexicographically = [&quot;mobile&quot;,&quot;moneypot&quot;,&quot;monitor&quot;,&quot;mouse&quot;,&quot;mousepad&quot;].
After typing m and mo all products match and we show user [&quot;mobile&quot;,&quot;moneypot&quot;,&quot;monitor&quot;].
After typing mou, mous and mouse the system suggests [&quot;mouse&quot;,&quot;mousepad&quot;].


<strong class="example">Example 2:**



**Input:** products = [&quot;havana&quot;], searchWord = &quot;havana&quot;
**Output:** [[&quot;havana&quot;],[&quot;havana&quot;],[&quot;havana&quot;],[&quot;havana&quot;],[&quot;havana&quot;],[&quot;havana&quot;]]
**Explanation:** The only word &quot;havana&quot; will be always suggested while typing the search word.


 

**Constraints:**



	- `1 <= products.length <= 1000`
	- `1 <= products[i].length <= 3000`
	- `1 <= sum(products[i].length) <= 2 * 10^4`
	- All the strings of `products` are **unique**.
	- `products[i]` consists of lowercase English letters.
	- `1 <= searchWord.length <= 1000`
	- `searchWord` consists of lowercase English letters.

---

## 🪄 Hints
> 💡 Brute force is a good choice because length of the string is ≤ 1000.
> 💡 Binary search the answer.

## 💻 My Solution

```cpp
class Solution {
public:
    vector<vector<string>> suggestedProducts(vector<string>& products, string searchWord) {
        sort(products.begin(), products.end());

        vector<vector<string>> ans;
        string prefix;

        for (char c : searchWord) {
            prefix += c;

            auto it = lower_bound(products.begin(), products.end(), prefix);

            vector<string> curr;
            for (int i = 0; i < 3 && it + i != products.end(); i++) {
                string &s = *(it + i);
                if (s.compare(0, prefix.size(), prefix) == 0)
                    curr.push_back(s);
                else
                    break;
            }

            ans.push_back(curr);
        }

        return ans;
    }
};

```

---

## 🧪 Sample Test Case

```
["mobile","mouse","moneypot","monitor","mousepad"]
"mouse"
```

---

## 🔍 Approach & Intuition

> This problem primarily involves **Array** techniques.
> The key insight is to leverage `O(log n)` time complexity
> by applying array to efficiently reach the solution.
> Space usage is kept at `O(n)` by optimizing auxiliary structures.

---

<div align="center">

*Part of my [dsa-everyday](https://github.com/MridulSharma02/dsa-everyday) journey*
*🔥 Consistency is the key to mastery*

</div>
