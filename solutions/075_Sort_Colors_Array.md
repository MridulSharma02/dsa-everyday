<div align="center">

# 📦 75. Sort Colors

*Pushed on December 30, 2026 · Problem #205 in my journey*

</div>

---

## 📊 Problem Info

| 🏷️ Field             | 📋 Details                |
|----------------------|---------------------------|
| **Difficulty**       | 🟡 Medium |
| **Topic**            | 📦 Array   |
| **Time Complexity**  | ⏱️ `O(n)`             |
| **Space Complexity** | 🧠 `O(1)`            |
| **Acceptance Rate**  | ✅ 70.4%              |
| **Language**         | 🔠 C++         |

**Tags:** `Array` `Two Pointers` `Sorting` `Quicksort` `Bubble Sort`

---

## 🧩 Problem Description

You are given an array `nums` with `n` objects colored red, white, or blue, sort them **<a href="https://en.wikipedia.org/wiki/In-place_algorithm" target="_blank">in-place</a> **so that objects of the same color are adjacent, with the colors in the order red, white, and blue.


We will use the integers 0, 1, and 2 to represent the color red, white, and blue, respectively.


You must solve this problem without using the library&#39;s sort function.


 

<strong class="example">Example 1:**


<div class="example-block">
**Input:** <span class="example-io">nums = [2,0,2,1,1,0]</span>


**Output:** <span class="example-io">[0,0,1,1,2,2]</span>


**Explanation:**


The array has two 0s, two 1s, and two 2s. Sorting them in-place places all 0s first, then all 1s, then all 2s.

</div>

<strong class="example">Example 2:**


<div class="example-block">
**Input:** <span class="example-io">nums = [2,0,1]</span>


**Output:** <span class="example-io">[0,1,2]</span>


**Explanation:**


The array has one each of 0, 1, and 2, arranged in-place in the order 0, 1, 2.

</div>

 

**Constraints:**



	- `n == nums.length`
	- `1 <= n <= 300`
	- `nums[i]` is either 0, 1, or 2.


 

**Follow up:** Could you come up with a one-pass algorithm using only constant extra space?

---

## 🪄 Hints
> 💡 A rather straight forward solution is a two-pass algorithm using counting sort.
> 💡 Iterate the array counting number of 0's, 1's, and 2's.

## 💻 My Solution

```cpp
class Solution {
public:
    void sortColors(vector<int>& nums) {
        int low=0,mid=0,high=nums.size()-1;

        while(mid<=high){
            if(nums[mid]==0){
                swap(nums[low],nums[mid]);
                low++;
                mid++;
            }
            else if(nums[mid]==1){
                mid++;
            }
            else{
                swap(nums[mid],nums[high]);
                high--;
            }
        }
    }
};

```

---

## 🧪 Sample Test Case

```
[2,0,2,1,1,0]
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
