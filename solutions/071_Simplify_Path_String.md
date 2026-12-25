<div align="center">

# 🔤 71. Simplify Path

*Pushed on December 25, 2026 · Problem #200 in my journey*

</div>

---

## 📊 Problem Info

| 🏷️ Field             | 📋 Details                |
|----------------------|---------------------------|
| **Difficulty**       | 🟡 Medium |
| **Topic**            | 🔤 String   |
| **Time Complexity**  | ⏱️ `O(n)`             |
| **Space Complexity** | 🧠 `O(1)`            |
| **Acceptance Rate**  | ✅ 52.0%              |
| **Language**         | 🔠 C++         |

**Tags:** `String` `Stack`

---

## 🧩 Problem Description

You are given an *absolute* path for a Unix-style file system, which always begins with a slash `&#39;/&#39;`. Your task is to transform this absolute path into its **simplified canonical path**.


The *rules* of a Unix-style file system are as follows:



	- A single period `&#39;.&#39;` represents the current directory.
	- A double period `&#39;..&#39;` represents the previous/parent directory.
	- Multiple consecutive slashes such as `&#39;//&#39;` and `&#39;///&#39;` are treated as a single slash `&#39;/&#39;`.
	- Any sequence of periods that does **not match** the rules above should be treated as a **valid directory or** **file ****name**. For example, `&#39;...&#39; `and `&#39;....&#39;` are valid directory or file names.


The simplified canonical path should follow these *rules*:



	- The path must start with a single slash `&#39;/&#39;`.
	- Directories within the path must be separated by exactly one slash `&#39;/&#39;`.
	- The path must not end with a slash `&#39;/&#39;`, unless it is the root directory.
	- The path must not have any single or double periods (`&#39;.&#39;` and `&#39;..&#39;`) used to denote current or parent directories.


Return the **simplified canonical path**.


 

<strong class="example">Example 1:**


<div class="example-block">
**Input:** <span class="example-io">path = &quot;/home/&quot;</span>


**Output:** <span class="example-io">&quot;/home&quot;</span>


**Explanation:**


The trailing slash should be removed.

</div>

<strong class="example">Example 2:**


<div class="example-block">
**Input:** <span class="example-io">path = &quot;/home//foo/&quot;</span>


**Output:** <span class="example-io">&quot;/home/foo&quot;</span>


**Explanation:**


Multiple consecutive slashes are replaced by a single one.

</div>

<strong class="example">Example 3:**


<div class="example-block">
**Input:** <span class="example-io">path = &quot;/home/user/Documents/../Pictures&quot;</span>


**Output:** <span class="example-io">&quot;/home/user/Pictures&quot;</span>


**Explanation:**


A double period `&quot;..&quot;` refers to the directory up a level (the parent directory).

</div>

<strong class="example">Example 4:**


<div class="example-block">
**Input:** <span class="example-io">path = &quot;/../&quot;</span>


**Output:** <span class="example-io">&quot;/&quot;</span>


**Explanation:**


Going one level up from the root directory is not possible.

</div>

<strong class="example">Example 5:**


<div class="example-block">
**Input:** <span class="example-io">path = &quot;/.../a/../b/c/../d/./&quot;</span>


**Output:** <span class="example-io">&quot;/.../b/d&quot;</span>


**Explanation:**


`&quot;...&quot;` is a valid name for a directory in this problem.

</div>

 

**Constraints:**



	- `1 <= path.length <= 3000`
	- `path` consists of English letters, digits, period `&#39;.&#39;`, slash `&#39;/&#39;` or `&#39;_&#39;`.
	- `path` is a valid absolute Unix path.

---

## 💻 My Solution

```cpp
class Solution {
public:
    string simplifyPath(string path) {
        vector<string> st;
        string curr;

        path += '/';
        for(char c : path){
            if(c == '/'){
                if(curr == "" || curr == "."){
                    // ignore
                }
                else if(curr == ".."){
                    if(!st.empty())
                        st.pop_back();
                }
                else{
                    st.push_back(curr);
                }
                curr = "";
            }
            else{
                curr += c;
            }
        }
        if(st.empty())
            return "/";

        string ans;
        for(string s : st)
            ans += "/" + s;

        return ans;
    }
};

```

---

## 🧪 Sample Test Case

```
"/home/"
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
