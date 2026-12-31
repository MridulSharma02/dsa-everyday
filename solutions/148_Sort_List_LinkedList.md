<div align="center">

# 🔗 148. Sort List

*Pushed on December 31, 2026 · Problem #206 in my journey*

</div>

---

## 📊 Problem Info

| 🏷️ Field             | 📋 Details                |
|----------------------|---------------------------|
| **Difficulty**       | 🟡 Medium |
| **Topic**            | 🔗 Linked List   |
| **Time Complexity**  | ⏱️ `O(n)`             |
| **Space Complexity** | 🧠 `O(1)`            |
| **Acceptance Rate**  | ✅ 65.9%              |
| **Language**         | 🔠 C++         |

**Tags:** `Linked List` `Two Pointers` `Divide and Conquer` `Sorting` `Merge Sort`

---

## 🧩 Problem Description

Given the `head` of a linked list, return *the list after sorting it in **ascending order***.


 

<strong class="example">Example 1:**

<img alt="" src="https://assets.leetcode.com/uploads/2020/09/14/sort_list_1.jpg" style="width: 450px; height: 194px;" />

**Input:** head = [4,2,1,3]
**Output:** [1,2,3,4]


<strong class="example">Example 2:**

<img alt="" src="https://assets.leetcode.com/uploads/2020/09/14/sort_list_2.jpg" style="width: 550px; height: 184px;" />

**Input:** head = [-1,5,3,4,0]
**Output:** [-1,0,3,4,5]


<strong class="example">Example 3:**



**Input:** head = []
**Output:** []


 

**Constraints:**



	- The number of nodes in the list is in the range `[0, 5 * 10^4]`.
	- `-10^5 <= Node.val <= 10^5`


 

**Follow up:** Can you sort the linked list in `O(n logn)` time and `O(1)` memory (i.e. constant space)?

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
    ListNode* sortList(ListNode* head) {
        // Base case
        if (head==nullptr || head->next==nullptr){
            return head;
        }

        // Find middle of linked list
        ListNode* slow=head;
        ListNode* fast=head;
        ListNode* prev=nullptr;
        while (fast!=nullptr && fast->next!=nullptr) {
            prev=slow;
            slow=slow->next;
            fast=fast->next->next;
        }

        // Divide the list into two halves
        prev->next=nullptr;

        // Recursively sort both halves
        ListNode* left=sortList(head);
        ListNode* right=sortList(slow);

        // Merge both sorted halves
        return merge(left,right);
    }

    ListNode* merge(ListNode* left, ListNode* right) {
        ListNode dummy(0);
        ListNode* tail=&dummy;
        while (left!=nullptr && right!=nullptr){
            if (left->val <= right->val){
                tail->next=left;
                left=left->next;
            }
            else{
                tail->next=right;
                right=right->next;
            }
            tail=tail->next;
        }

        if (left!=nullptr) {
            tail->next=left;
        }

        if (right!=nullptr) {
            tail->next=right;
        }

        return dummy.next;
    }
};

```

---

## 🧪 Sample Test Case

```
[4,2,1,3]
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
