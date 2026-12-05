<div align="center">

# 🔗 206. Reverse Linked List

*Pushed on December 05, 2026 · Problem #179 in my journey*

</div>

---

## 📊 Problem Info

| 🏷️ Field             | 📋 Details                |
|----------------------|---------------------------|
| **Difficulty**       | 🟢 Easy |
| **Topic**            | 🔗 Linked List   |
| **Time Complexity**  | ⏱️ `O(n)`             |
| **Space Complexity** | 🧠 `O(n)`            |
| **Acceptance Rate**  | ✅ 81.2%              |
| **Language**         | 🔠 C++         |

**Tags:** `Linked List` `Recursion`

---

## 🧩 Problem Description

Given the `head` of a singly linked list, reverse the list, and return *the reversed list*.


 

<strong class="example">Example 1:**

<img alt="" src="https://assets.leetcode.com/uploads/2021/02/19/rev1ex1.jpg" style="width: 542px; height: 222px;" />

**Input:** head = [1,2,3,4,5]
**Output:** [5,4,3,2,1]


<strong class="example">Example 2:**

<img alt="" src="https://assets.leetcode.com/uploads/2021/02/19/rev1ex2.jpg" style="width: 182px; height: 222px;" />

**Input:** head = [1,2]
**Output:** [2,1]


<strong class="example">Example 3:**



**Input:** head = []
**Output:** []


 

**Constraints:**



	- The number of nodes in the list is the range `[0, 5000]`.
	- `-5000 <= Node.val <= 5000`


 

**Follow up:** A linked list can be reversed either iteratively or recursively. Could you implement both?

---

## 💻 My Solution

```cpp
class Solution {
public:
    ListNode* reverseList(ListNode* head) {
        ListNode* prev = nullptr;
        
        while (head) {
            ListNode* nextNode = head->next;
            head->next = prev;
            prev = head;
            head = nextNode;
        }

        return prev;
    }
};

```

---

## 🧪 Sample Test Case

```
[1,2,3,4,5]
```

---

## 🔍 Approach & Intuition

> This problem primarily involves **Linked List** techniques.
> The key insight is to leverage `O(n)` time complexity
> by applying linked list to efficiently reach the solution.
> Space usage is kept at `O(n)` by optimizing auxiliary structures.

---

<div align="center">

*Part of my [dsa-everyday](https://github.com/MridulSharma02/dsa-everyday) journey*
*🔥 Consistency is the key to mastery*

</div>
