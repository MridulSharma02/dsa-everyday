<div align="center">

# 📦 35. Search Insert Position

*Pushed on December 19, 2026 · Problem #194 in my journey*

</div>

---

## 📊 Problem Info

| 🏷️ Field             | 📋 Details                |
|----------------------|---------------------------|
| **Difficulty**       | 🟢 Easy |
| **Topic**            | 📦 Array   |
| **Time Complexity**  | ⏱️ `O(log n)`             |
| **Space Complexity** | 🧠 `O(1)`            |
| **Acceptance Rate**  | ✅ 52.8%              |
| **Language**         | 🔠 Python         |

**Tags:** `Array` `Binary Search`

---

## 🧩 Problem Description

Given a sorted array of distinct integers and a target value, return the index if the target is found. If not, return the index where it would be if it were inserted in order.


You must write an algorithm with `O(log n)` runtime complexity.


 

<strong class="example">Example 1:**



**Input:** nums = [1,3,5,6], target = 5
**Output:** 2


<strong class="example">Example 2:**



**Input:** nums = [1,3,5,6], target = 2
**Output:** 1


<strong class="example">Example 3:**



**Input:** nums = [1,3,5,6], target = 7
**Output:** 4


 

**Constraints:**



	- `1 <= nums.length <= 10^4`
	- `-10^4 <= nums[i] <= 10^4`
	- `nums` contains **distinct** values sorted in **ascending** order.
	- `-10^4 <= target <= 10^4`

---

## 💻 My Solution

```python
class Solution(object):
    def searchInsert(self, nums, target):
        left,right=0,len(nums)-1
        while left<=right:
            mid=(left+right)//2
            if nums[mid]==target:
                return mid              
            elif nums[mid]<target:
                left = mid + 1        
            else:
                right = mid - 1        
        return left     
        

```

---

## 🧪 Sample Test Case

```
[1,3,5,6]
5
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
