<div align="center">

# 🔗 61. Rotate List

*Pushed on December 13, 2026 · Problem #187 in my journey*

</div>

---

## 📊 Problem Info

| 🏷️ Field             | 📋 Details                |
|----------------------|---------------------------|
| **Difficulty**       | 🟡 Medium |
| **Topic**            | 🔗 Linked List   |
| **Time Complexity**  | ⏱️ `O(n)`             |
| **Space Complexity** | 🧠 `O(1)`            |
| **Acceptance Rate**  | ✅ 43.7%              |
| **Language**         | 🔠 C++         |

**Tags:** `Linked List` `Two Pointers`

---

## 🧩 Problem Description

Given the `head` of a linked list, rotate the list to the right by `k` places.


 

<strong class="example">Example 1:**

<img alt="" src="https://assets.leetcode.com/uploads/2020/11/13/rotate1.jpg" style="width: 450px; height: 191px;" />

**Input:** head = [1,2,3,4,5], k = 2
**Output:** [4,5,1,2,3]


<strong class="example">Example 2:**

<img alt="" src="https://assets.leetcode.com/uploads/2020/11/13/roate2.jpg" style="width: 305px; height: 350px;" />

**Input:** head = [0,1,2], k = 4
**Output:** [2,0,1]


 

**Constraints:**



	- The number of nodes in the list is in the range `[0, 500]`.
	- `-100 <= Node.val <= 100`
	- `0 <= k <= 2 * 10^9`

---

## 💻 My Solution

```cpp
/**
 * Definition for singly-linked list.
 * struct ListNode {
 *     int val;
 *     ListNode *next;
 *     ListNode() : val(0), next(nullptr) {}
 *     ListNode(int x) : val(x), next(nullptr) {}
 *     ListNode(int x, ListNode *next) : val(x), next(next) {}
 * };
 */

class Solution {
public:
    ListNode* rotateRight(ListNode* head, int k) {
        if(head==NULL || head->next==NULL) return head;

        int n=1;
        ListNode* curr=head;
        while(curr->next!=NULL){
            curr=curr->next;
            n++;
        }

        k=k%n;
        if(k==0) return head;
        curr->next=head;

        int steps=n-k;
        curr=head;
        for(int i=1;i<steps;i++) {
            curr=curr->next;
        }

        head=curr->next;
        curr->next=NULL;

        return head;
    }
};

```

---

## 🧪 Sample Test Case

```
[1,2,3,4,5]
2
```

---

## 🔍 Approach & Intuition

> This problem primarily involves **Linked List** techniques.
> The key insight is to leverage `O(n)` time complexity
> by applying linked list to efficiently reach the solution.
> Space usage is kept at `O(1)` by optimizing auxiliary structures.

---

<div align="center">

*Part of my [dsa-everyday](https://github.com/MridulSharma02/dsa-everyday) journey*
*🔥 Consistency is the key to mastery*

</div>
