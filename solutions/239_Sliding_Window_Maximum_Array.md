<div align="center">

# 📦 239. Sliding Window Maximum

*Pushed on December 27, 2026 · Problem #202 in my journey*

</div>

---

## 📊 Problem Info

| 🏷️ Field             | 📋 Details                |
|----------------------|---------------------------|
| **Difficulty**       | 🔴 Hard |
| **Topic**            | 📦 Array   |
| **Time Complexity**  | ⏱️ `O(n)`             |
| **Space Complexity** | 🧠 `O(1)`            |
| **Acceptance Rate**  | ✅ 49.5%              |
| **Language**         | 🔠 C++         |

**Tags:** `Array` `Queue` `Sliding Window` `Heap (Priority Queue)` `Monotonic Queue` `Range Minimum/Maximum Query`

---

## 🧩 Problem Description

You are given an array of integers `nums`, there is a sliding window of size `k` which is moving from the very left of the array to the very right. You can only see the `k` numbers in the window. Each time the sliding window moves right by one position.


Return *the max sliding window*.


 

<strong class="example">Example 1:**



**Input:** nums = [1,3,-1,-3,5,3,6,7], k = 3
**Output:** [3,3,5,5,6,7]
**Explanation:** 
Window position                Max
---------------               -----
[1  3  -1] -3  5  3  6  7       **3**
 1 [3  -1  -3] 5  3  6  7       **3**
 1  3 [-1  -3  5] 3  6  7      ** 5**
 1  3  -1 [-3  5  3] 6  7       **5**
 1  3  -1  -3 [5  3  6] 7       **6**
 1  3  -1  -3  5 [3  6  7]      **7**


<strong class="example">Example 2:**



**Input:** nums = [1], k = 1
**Output:** [1]


 

**Constraints:**



	- `1 <= nums.length <= 10^5`
	- `-10^4 <= nums[i] <= 10^4`
	- `1 <= k <= nums.length`

---

## 🪄 Hints
> 💡 How about using a data structure such as deque (double-ended queue)?
> 💡 The queue size need not be the same as the window’s size.

## 💻 My Solution

```cpp
class Solution {
public:
    vector<int> maxSlidingWindow(vector<int>& nums, int k) {
        deque<int> dq;
        vector<int> ans;

        for(int i=0;i<nums.size();i++){
            while(!dq.empty() && dq.front()<=i-k)
                dq.pop_front();

            while(!dq.empty() && nums[dq.back()]<=nums[i])
                dq.pop_back();

            dq.push_back(i);

            if(i>=k-1)
                ans.push_back(nums[dq.front()]);
        }

        return ans;
    }
};

```

---

## 🧪 Sample Test Case

```
[1,3,-1,-3,5,3,6,7]
3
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
