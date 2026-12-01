<div align="center">

# 💻 190. Reverse Bits

*Pushed on December 01, 2026 · Problem #176 in my journey*

</div>

---

## 📊 Problem Info

| 🏷️ Field             | 📋 Details                |
|----------------------|---------------------------|
| **Difficulty**       | 🟢 Easy |
| **Topic**            | 💻 Divide and Conquer   |
| **Time Complexity**  | ⏱️ `O(1)`             |
| **Space Complexity** | 🧠 `O(1)`            |
| **Acceptance Rate**  | ✅ 69.8%              |
| **Language**         | 🔠 C++         |

**Tags:** `Divide and Conquer` `Bit Manipulation`

---

## 🧩 Problem Description

Reverse bits of a given 32 bits signed integer.


 

<strong class="example">Example 1:**


<div class="example-block">
**Input:** <span class="example-io">n = 43261596</span>


**Output:** <span class="example-io">964176192</span>


**Explanation:**


<table>
	<tbody>
		<tr>
			<th>Integer</th>
			<th>Binary</th>
		</tr>
		<tr>
			<td>43261596</td>
			<td>00000010100101000001111010011100</td>
		</tr>
		<tr>
			<td>964176192</td>
			<td>00111001011110000010100101000000</td>
		</tr>
	</tbody>
</table>
</div>

<strong class="example">Example 2:**


<div class="example-block">
**Input:** <span class="example-io">n = 2147483644</span>


**Output:** <span class="example-io">1073741822</span>


**Explanation:**


<table>
	<tbody>
		<tr>
			<th>Integer</th>
			<th>Binary</th>
		</tr>
		<tr>
			<td>2147483644</td>
			<td>01111111111111111111111111111100</td>
		</tr>
		<tr>
			<td>1073741822</td>
			<td>00111111111111111111111111111110</td>
		</tr>
	</tbody>
</table>
</div>

 

**Constraints:**



	- `0 <= n <= 2^31 - 2`
	- `n` is even.


 

**Follow up:** If this function is called many times, how would you optimize it?

---

## 💻 My Solution

```cpp
class Solution {
public:
    int reverseBits(int n) {
        int ans=0;
        for (int i=0;i<32;i++){
            ans=ans<<1;     
            ans=ans | (n&1);
            n=n>>1;          
        }

        return ans;
    }
};

```

---

## 🧪 Sample Test Case

```
43261596
```

---

## 🔍 Approach & Intuition

> This problem primarily involves **Divide and Conquer** techniques.
> The key insight is to leverage `O(1)` time complexity
> by applying divide and conquer to efficiently reach the solution.
> Space usage is kept at `O(1)` by optimizing auxiliary structures.

---

<div align="center">

*Part of my [dsa-everyday](https://github.com/MridulSharma02/dsa-everyday) journey*
*🔥 Consistency is the key to mastery*

</div>
