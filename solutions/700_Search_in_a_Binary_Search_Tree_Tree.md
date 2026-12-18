<div align="center">

# 🌳 700. Search in a Binary Search Tree

*Pushed on December 18, 2026 · Problem #193 in my journey*

</div>

---

## 📊 Problem Info

| 🏷️ Field             | 📋 Details                |
|----------------------|---------------------------|
| **Difficulty**       | 🟢 Easy |
| **Topic**            | 🌳 Tree   |
| **Time Complexity**  | ⏱️ `O(n)`             |
| **Space Complexity** | 🧠 `O(1)`            |
| **Acceptance Rate**  | ✅ 83.4%              |
| **Language**         | 🔠 Python         |

**Tags:** `Tree` `Binary Search Tree` `Binary Tree`

---

## 🧩 Problem Description

You are given the `root` of a binary search tree (BST) and an integer `val`.


Find the node in the BST that the node&#39;s value equals `val` and return the subtree rooted with that node. If such a node does not exist, return `null`.


 

<strong class="example">Example 1:**

<img alt="" src="https://assets.leetcode.com/uploads/2021/01/12/tree1.jpg" style="width: 422px; height: 302px;" />

**Input:** root = [4,2,7,1,3], val = 2
**Output:** [2,1,3]


<strong class="example">Example 2:**

<img alt="" src="https://assets.leetcode.com/uploads/2021/01/12/tree2.jpg" style="width: 422px; height: 302px;" />

**Input:** root = [4,2,7,1,3], val = 5
**Output:** []


 

**Constraints:**



	- The number of nodes in the tree is in the range `[1, 5000]`.
	- `1 <= Node.val <= 10^7`
	- `root` is a binary search tree.
	- `1 <= val <= 10^7`

---

## 💻 My Solution

```python
# Definition for a binary tree node.
# class TreeNode(object):
#     def __init__(self, val=0, left=None, right=None):
#         self.val = val
#         self.left = left
#         self.right = right
class Solution(object):
    def searchBST(self, root, val):
        """
        :type root: TreeNode
        :type val: int
        :rtype: TreeNode
        """
        while root:
            if root.val == val:
                return root
            elif val < root.val:
                root = root.left
            else:
                root = root.right

        return None
        

```

---

## 🧪 Sample Test Case

```
[4,2,7,1,3]
2
```

---

## 🔍 Approach & Intuition

> This problem primarily involves **Tree** techniques.
> The key insight is to leverage `O(n)` time complexity
> by applying tree to efficiently reach the solution.
> Space usage is kept at `O(1)` by optimizing auxiliary structures.

---

<div align="center">

*Part of my [dsa-everyday](https://github.com/MridulSharma02/dsa-everyday) journey*
*🔥 Consistency is the key to mastery*

</div>
