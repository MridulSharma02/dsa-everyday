<div align="center">

# 📦 136. Single Number

*Pushed on December 26, 2026 · Problem #201 in my journey*

</div>

---

## 📊 Problem Info

| 🏷️ Field             | 📋 Details                |
|----------------------|---------------------------|
| **Difficulty**       | 🟢 Easy |
| **Topic**            | 📦 Array   |
| **Time Complexity**  | ⏱️ `O(1)`             |
| **Space Complexity** | 🧠 `O(1)`            |
| **Acceptance Rate**  | ✅ 78.6%              |
| **Language**         | 🔠 Python         |

**Tags:** `Array` `Bit Manipulation`

---

## 🧩 Problem Description

Given a **non-empty** array of integers `nums`, every element appears *twice* except for one. Find that single one.


You must implement a solution with a linear runtime complexity and use only constant extra space.


 

<strong class="example">Example 1:**


<div class="example-block">
**Input:** <span class="example-io">nums = [2,2,1]</span>


**Output:** <span class="example-io">1</span>

</div>

<strong class="example">Example 2:**


<div class="example-block">
**Input:** <span class="example-io">nums = [4,1,2,1,2]</span>


**Output:** <span class="example-io">4</span>

</div>

<strong class="example">Example 3:**


<div class="example-block">
**Input:** <span class="example-io">nums = [1]</span>


**Output:** <span class="example-io">1</span>

</div>

 

**Constraints:**



	- `1 <= nums.length <= 3 * 10^4`
	- `-3 * 10^4 <= nums[i] <= 3 * 10^4`
	- Each element in the array appears twice except for one element which appears only once.

---

## 🪄 Hints
> 💡 Think about the XOR (^) operator's property.

## 💻 My Solution

```python
class Solution(object):
    def singleNumber(self, nums):
        """
        :type nums: List[int]
        :rtype: int
        """
        ans = 0

        for num in nums:
            ans ^= num

        return ans

```

---

## 🧪 Sample Test Case

```
[2,2,1]
```

---

## 🔍 Approach & Intuition

> This problem primarily involves **Array** techniques.
> The key insight is to leverage `O(1)` time complexity
> by applying array to efficiently reach the solution.
> Space usage is kept at `O(1)` by optimizing auxiliary structures.

---

<div align="center">

*Part of my [dsa-everyday](https://github.com/MridulSharma02/dsa-everyday) journey*
*🔥 Consistency is the key to mastery*

</div>
