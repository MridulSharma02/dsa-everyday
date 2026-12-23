<div align="center">

# 📦 1260. Shift 2D Grid

*Pushed on December 23, 2026 · Problem #198 in my journey*

</div>

---

## 📊 Problem Info

| 🏷️ Field             | 📋 Details                |
|----------------------|---------------------------|
| **Difficulty**       | 🟢 Easy |
| **Topic**            | 📦 Array   |
| **Time Complexity**  | ⏱️ `O(n)`             |
| **Space Complexity** | 🧠 `O(1)`            |
| **Acceptance Rate**  | ✅ 74.6%              |
| **Language**         | 🔠 C++         |

**Tags:** `Array` `Matrix` `Simulation`

---

## 🧩 Problem Description

Given a 2D `grid` of size `m x n` and an integer `k`. You need to shift the `grid` `k` times.


In one shift operation:



	- Element at `grid[i][j]` moves to `grid[i][j + 1]`.
	- Element at `grid[i][n - 1]` moves to `grid[i + 1][0]`.
	- Element at `grid[m - 1][n - 1]` moves to `grid[0][0]`.


Return the *2D grid* after applying shift operation `k` times.


 

<strong class="example">Example 1:**

<img alt="" src="https://assets.leetcode.com/uploads/2019/11/05/e1.png" style="width: 400px; height: 178px;" />

**Input:** `grid` = [[1,2,3],[4,5,6],[7,8,9]], k = 1
**Output:** [[9,1,2],[3,4,5],[6,7,8]]


<strong class="example">Example 2:**

<img alt="" src="https://assets.leetcode.com/uploads/2019/11/05/e2.png" style="width: 400px; height: 166px;" />

**Input:** `grid` = [[3,8,1,9],[19,7,2,5],[4,6,11,10],[12,0,21,13]], k = 4
**Output:** [[12,0,21,13],[3,8,1,9],[19,7,2,5],[4,6,11,10]]


<strong class="example">Example 3:**



**Input:** `grid` = [[1,2,3],[4,5,6],[7,8,9]], k = 9
**Output:** [[1,2,3],[4,5,6],[7,8,9]]


 

**Constraints:**



	- `m == grid.length`
	- `n == grid[i].length`
	- `1 <= m <= 50`
	- `1 <= n <= 50`
	- `-1000 <= grid[i][j] <= 1000`
	- `0 <= k <= 100`

---

## 🪄 Hints
> 💡 Simulate step by step. move grid[i][j] to grid[i][j+1]. handle last column of the grid.
> 💡 Put the matrix row by row to a vector. take k % vector.length and move last k of the vector to the beginning. put the vector to the matrix back the same way.

## 💻 My Solution

```cpp
class Solution {
public:
    vector<vector<int>> shiftGrid(vector<vector<int>>& grid, int k) {
        int m=grid.size();
        int n=grid[0].size();
        int total=m*n;
        k%=total;

        vector<vector<int>> ans(m,vector<int>(n));
        for(int i=0;i<m;i++){
            for(int j=0;j<n;j++){
                int idx=i*n+j;
                int newIdx=(idx+k)%total;
                
                ans[newIdx/n][newIdx%n]=grid[i][j];
            }
        }

        return ans;
    }
};

```

---

## 🧪 Sample Test Case

```
[[1,2,3],[4,5,6],[7,8,9]]
1
```

---

## 🔍 Approach & Intuition

> This problem primarily involves **Array** techniques.
> The key insight is to leverage `O(n)` time complexity
> by applying array to efficiently reach the solution.
> Space usage is kept at `O(1)` by optimizing auxiliary structures.

---

<div align="center">

*Part of my [dsa-everyday](https://github.com/MridulSharma02/dsa-everyday) journey*
*🔥 Consistency is the key to mastery*

</div>
