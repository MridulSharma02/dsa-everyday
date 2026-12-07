<div align="center">

# 📦 493. Reverse Pairs

*Pushed on December 07, 2026 · Problem #181 in my journey*

</div>

---

## 📊 Problem Info

| 🏷️ Field             | 📋 Details                |
|----------------------|---------------------------|
| **Difficulty**       | 🔴 Hard |
| **Topic**            | 📦 Array   |
| **Time Complexity**  | ⏱️ `O(log n)`             |
| **Space Complexity** | 🧠 `O(1)`            |
| **Acceptance Rate**  | ✅ 35.7%              |
| **Language**         | 🔠 C++         |

**Tags:** `Array` `Binary Search` `Divide and Conquer` `Binary Indexed Tree` `Segment Tree` `Merge Sort` `Ordered Set` `Treap`

---

## 🧩 Problem Description

Given an integer array `nums`, return *the number of **reverse pairs** in the array*.


A **reverse pair** is a pair `(i, j)` where:



	- `0 <= i < j < nums.length` and
	- `nums[i] > 2 * nums[j]`.


 

<strong class="example">Example 1:**



**Input:** nums = [1,3,2,3,1]
**Output:** 2
**Explanation:** The reverse pairs are:
(1, 4) --> nums[1] = 3, nums[4] = 1, 3 > 2 * 1
(3, 4) --> nums[3] = 3, nums[4] = 1, 3 > 2 * 1


<strong class="example">Example 2:**



**Input:** nums = [2,4,3,5,1]
**Output:** 3
**Explanation:** The reverse pairs are:
(1, 4) --> nums[1] = 4, nums[4] = 1, 4 > 2 * 1
(2, 4) --> nums[2] = 3, nums[4] = 1, 3 > 2 * 1
(3, 4) --> nums[3] = 5, nums[4] = 1, 5 > 2 * 1


 

**Constraints:**



	- `1 <= nums.length <= 5 * 10^4`
	- `-2^31 <= nums[i] <= 2^31 - 1`

---

## 🪄 Hints
> 💡 Use the merge-sort technique.
> 💡 Divide the array into two parts and sort them.

## 💻 My Solution

```cpp
class Solution {
public:
    long long ans=0;
    void merge(vector<int>& nums,int l,int mid,int r){
        int j=mid+1;
        for(int i=l;i<=mid;i++){
            while(j<=r && (long long)nums[i]>2LL*nums[j])
                j++;

            ans += j-(mid+1);
        }
        vector<int> temp;
        int i=l;
        j=mid+1;
        while(i<=mid && j<=r){
            if(nums[i]<=nums[j])
                temp.push_back(nums[i++]);
            else
                temp.push_back(nums[j++]);
        }
        while(i<=mid)
            temp.push_back(nums[i++]);

        while(j<=r)
            temp.push_back(nums[j++]);

        for(int k=0;k<temp.size();k++)
            nums[l+k]=temp[k];
    }
    void sort(vector<int>& nums,int l,int r){
        if(l>=r)
            return;

        int mid=l+(r-l)/2;

        sort(nums,l,mid);
        sort(nums,mid+1,r);
        merge(nums,l,mid,r);
    }
    int reversePairs(vector<int>& nums) {
        ans=0;
        sort(nums,0,nums.size()-1);
        return ans;
    }
};

```

---

## 🧪 Sample Test Case

```
[1,3,2,3,1]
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
