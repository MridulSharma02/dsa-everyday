<div align="center">

# 📦 74. Search a 2D Matrix

*Pushed on December 17, 2026 · Problem #192 in my journey*

</div>

---

## 📊 Problem Info

| 🏷️ Field             | 📋 Details                |
|----------------------|---------------------------|
| **Difficulty**       | 🟡 Medium |
| **Topic**            | 📦 Array   |
| **Time Complexity**  | ⏱️ `O(log n)`             |
| **Space Complexity** | 🧠 `O(1)`            |
| **Acceptance Rate**  | ✅ 54.3%              |
| **Language**         | 🔠 Python         |

**Tags:** `Array` `Binary Search` `Matrix`

---

## 🧩 Problem Description

You are given an `m x n` integer matrix `matrix` with the following two properties:



	- Each row is sorted in non-decreasing order.
	- The first integer of each row is greater than the last integer of the previous row.


Given an integer `target`, return `true` *if* `target` *is in* `matrix` *or* `false` *otherwise*.


You must write a solution in `O(log(m * n))` time complexity.


 

<strong class="example">Example 1:**

<img alt="" src="https://assets.leetcode.com/uploads/2020/10/05/mat.jpg" style="width: 322px; height: 242px;" />

**Input:** matrix = [[1,3,5,7],[10,11,16,20],[23,30,34,60]], target = 3
**Output:** true


<strong class="example">Example 2:**

<img alt="" src="https://assets.leetcode.com/uploads/2020/10/05/mat2.jpg" style="width: 322px; height: 242px;" />

**Input:** matrix = [[1,3,5,7],[10,11,16,20],[23,30,34,60]], target = 13
**Output:** false


 

**Constraints:**



	- `m == matrix.length`
	- `n == matrix[i].length`
	- `1 <= m, n <= 100`
	- `-10^4 <= matrix[i][j], target <= 10^4`

---

## 💻 My Solution

```python
class Solution(object):
    def searchMatrix(self, matrix, target):
        """
        :type matrix: List[List[int]]
        :type target: int
        :rtype: bool
        """
        m=len(matrix)
        n=len(matrix[0])
        left=0
        right=m*n-1
        while left<=right:
            mid=(left+right)//2
            # Convert 1D mid index → 2D row, col
            row=mid//n
            col=mid%n
            val=matrix[row][col]
            if val==target:
                return True           
            elif val<target:
                left=mid+1        
            else:
                right=mid-1     
        return False
        

```

---

## 🧪 Sample Test Case

```
[[1,3,5,7],[10,11,16,20],[23,30,34,60]]
3
```

---

## 🔍 Approach & Intuition

> This problem primarily involves **Array** techniques.
> The key insight is to leverage `O(log n)` time complexity
> by applying array to efficiently reach the solution.
> Space usage is kept at `O(1)` by optimizing auxiliary structures.

---

<div align="center">

*Part of my [dsa-everyday](https://github.com/MridulSharma02/dsa-everyday) journey*
*🔥 Consistency is the key to mastery*

</div>
