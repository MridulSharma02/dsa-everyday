<div align="center">

# 📦 73. Set Matrix Zeroes

*Pushed on December 22, 2026 · Problem #197 in my journey*

</div>

---

## 📊 Problem Info

| 🏷️ Field             | 📋 Details                |
|----------------------|---------------------------|
| **Difficulty**       | 🟡 Medium |
| **Topic**            | 📦 Array   |
| **Time Complexity**  | ⏱️ `O(n)`             |
| **Space Complexity** | 🧠 `O(n)`            |
| **Acceptance Rate**  | ✅ 64.0%              |
| **Language**         | 🔠 C++         |

**Tags:** `Array` `Hash Table` `Matrix`

---

## 🧩 Problem Description

Given an `m x n` integer matrix `matrix`, if an element is `0`, set its entire row and column to `0`&#39;s.


You must do it <a href="https://en.wikipedia.org/wiki/In-place_algorithm" target="_blank">in place</a>.


 

<strong class="example">Example 1:**

<img alt="" src="https://assets.leetcode.com/uploads/2020/08/17/mat1.jpg" style="width: 450px; height: 169px;" />

**Input:** matrix = [[1,1,1],[1,0,1],[1,1,1]]
**Output:** [[1,0,1],[0,0,0],[1,0,1]]


<strong class="example">Example 2:**

<img alt="" src="https://assets.leetcode.com/uploads/2020/08/17/mat2.jpg" style="width: 450px; height: 137px;" />

**Input:** matrix = [[0,1,2,0],[3,4,5,2],[1,3,1,5]]
**Output:** [[0,0,0,0],[0,4,5,0],[0,3,1,0]]


 

**Constraints:**



	- `m == matrix.length`
	- `n == matrix[0].length`
	- `1 <= m, n <= 200`
	- `-2^31 <= matrix[i][j] <= 2^31 - 1`


 

**Follow up:**



	- A straightforward solution using `O(mn)` space is probably a bad idea.
	- A simple improvement uses `O(m + n)` space, but still not the best solution.
	- Could you devise a constant space solution?

---

## 🪄 Hints
> 💡 If any cell of the matrix has a zero we can record its row and column number using additional memory.
But if you don't want to use extra memory then you can manipulate the array instead. i.e. simulating exactly what the question says.
> 💡 Setting cell values to zero on the fly while iterating might lead to discrepancies. What if you use some other integer value as your marker?
There is still a better approach for this problem with O(1) space.

## 💻 My Solution

```cpp
class Solution {
public:
    void setZeroes(vector<vector<int>>& matrix) {
        int m=matrix.size(),n=matrix[0].size();
        bool firstRow=false,firstCol=false;
        for(int i=0;i<m;i++)
            if(matrix[i][0]==0) firstCol=true;
        for(int j=0;j<n;j++)
            if(matrix[0][j]==0) firstRow=true;
        for(int i=1;i<m;i++){
            for(int j=1;j<n;j++){
                if(matrix[i][j]==0){
                    matrix[i][0]=0;
                    matrix[0][j]=0;
                }
            }
        }
        for(int i=1;i<m;i++){
            for(int j=1;j<n;j++){
                if(matrix[i][0]==0 || matrix[0][j]==0)
                    matrix[i][j]=0;
            }
        }
        if(firstRow){
            for(int j=0;j<n;j++)
                matrix[0][j]=0;
        }
        if(firstCol){
            for(int i=0;i<m;i++)
                matrix[i][0]=0;
        }
    }
};

```

---

## 🧪 Sample Test Case

```
[[1,1,1],[1,0,1],[1,1,1]]
```

---

## 🔍 Approach & Intuition

> This problem primarily involves **Array** techniques.
> The key insight is to leverage `O(n)` time complexity
> by applying array to efficiently reach the solution.
> Space usage is kept at `O(n)` by optimizing auxiliary structures.

---

<div align="center">

*Part of my [dsa-everyday](https://github.com/MridulSharma02/dsa-everyday) journey*
*🔥 Consistency is the key to mastery*

</div>
