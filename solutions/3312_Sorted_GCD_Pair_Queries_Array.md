<div align="center">

# 📦 3312. Sorted GCD Pair Queries

*Pushed on January 01, 2027 · Problem #207 in my journey*

</div>

---

## 📊 Problem Info

| 🏷️ Field             | 📋 Details                |
|----------------------|---------------------------|
| **Difficulty**       | 🔴 Hard |
| **Topic**            | 📦 Array   |
| **Time Complexity**  | ⏱️ `O(n)`             |
| **Space Complexity** | 🧠 `O(n)`            |
| **Acceptance Rate**  | ✅ 58.5%              |
| **Language**         | 🔠 C++         |

**Tags:** `Array` `Hash Table` `Math` `Binary Search` `Combinatorics` `Counting` `Number Theory` `Prefix Sum` `Euclidean Algorithm` `Greatest Common Divisor`

---

## 🧩 Problem Description

You are given an integer array `nums` of length `n` and an integer array `queries`.


Let `gcdPairs` denote an array obtained by calculating the <span data-keyword="gcd-function">GCD</span> of all possible pairs `(nums[i], nums[j])`, where `0 <= i < j < n`, and then sorting these values in **ascending** order.


For each query `queries[i]`, you need to find the element at index `queries[i]` in `gcdPairs`.


Return an integer array `answer`, where `answer[i]` is the value at `gcdPairs[queries[i]]` for each query.


The term `gcd(a, b)` denotes the **greatest common divisor** of `a` and `b`.


 

<strong class="example">Example 1:**


<div class="example-block">
**Input:** <span class="example-io">nums = [2,3,4], queries = [0,2,2]</span>


**Output:** <span class="example-io">[1,2,2]</span>


**Explanation:**


`gcdPairs = [gcd(nums[0], nums[1]), gcd(nums[0], nums[2]), gcd(nums[1], nums[2])] = [1, 2, 1]`.


After sorting in ascending order, `gcdPairs = [1, 1, 2]`.


So, the answer is `[gcdPairs[queries[0]], gcdPairs[queries[1]], gcdPairs[queries[2]]] = [1, 2, 2]`.

</div>

<strong class="example">Example 2:**


<div class="example-block">
**Input:** <span class="example-io">nums = [4,4,2,1], queries = [5,3,1,0]</span>


**Output:** <span class="example-io">[4,2,1,1]</span>


**Explanation:**


`gcdPairs` sorted in ascending order is `[1, 1, 1, 2, 2, 4]`.

</div>

<strong class="example">Example 3:**


<div class="example-block">
**Input:** <span class="example-io">nums = [2,2], queries = [0,0]</span>


**Output:** <span class="example-io">[2,2]</span>


**Explanation:**


`gcdPairs = [2]`.

</div>

 

**Constraints:**



	- `2 <= n == nums.length <= 10^5`
	- `1 <= nums[i] <= 5 * 10^4`
	- `1 <= queries.length <= 10^5`
	- `0 <= queries[i] < n * (n - 1) / 2`

---

## 🪄 Hints
> 💡 Try counting the number of pairs that have a GCD of <code>g</code.
> 💡 Use inclusion-exclusion.

## 💻 My Solution

```cpp
class Solution {
public:
    vector<int> gcdValues(vector<int>& nums, vector<long long>& queries) {
        int mx=*max_element(nums.begin(),nums.end());
        vector<int> freq(mx+1,0);
        for(int x:nums)
            freq[x]++;

        vector<long long> cnt(mx+1,0);

        // cnt[g] = pairs whose gcd is exactly g
        for(int g=mx;g>=1;g--){
            long long c=0;
            for(int j=g;j<=mx;j+=g)
                c+=freq[j];
            cnt[g]=c*(c-1)/2;
            for(int j=2*g;j<=mx;j+=g)
                cnt[g]-=cnt[j];
        }
        vector<long long> pref(mx+1,0);
        for(int i=1;i<=mx;i++)
            pref[i]=pref[i-1]+cnt[i];

        vector<int> ans;
        for(long long q:queries){
            int l=1,r=mx;
            while(l<r){
                int mid=l+(r-l)/2;
                if(pref[mid]>q)
                    r=mid;
                else
                    l=mid+1;
            }
            ans.push_back(l);
        }

        return ans;
    }
};

```

---

## 🧪 Sample Test Case

```
[2,3,4]
[0,2,2]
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
