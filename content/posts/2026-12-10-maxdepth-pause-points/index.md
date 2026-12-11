---
title: "2026-12-10 二叉树最大深度递归调用栈学习笔记（卡点 A / 卡点 B 嵌套）"
date: 2026-12-10
draft: false
tags: ["LeetCode", "递归", "调用栈", "二叉树", "学习笔记"]
math: true
ShowToc: true
TocOpen: true
cover:
  image: "cover.png"
  alt: "maxDepth 递归调用栈：卡在 A 的帧和卡在 B 的帧混在同一个栈里 / maxDepth call stack: frames paused at A and at B share one stack"
description: "用一棵先往左、再往右的树，逐步看 maxDepth 递归里每个栈帧卡在哪：卡点 A 等左孩子，卡点 B 等右孩子。卡点 B 的嵌套可以藏在卡点 A 的嵌套里面，调用栈只管一层层压进、弹出。"
---

这篇是我复习 [104. Maximum Depth of Binary Tree · 二叉树的最大深度](https://leetcode.com/problems/maximum-depth-of-binary-tree/) 时整理的笔记。代码只有四行，我想看清的是：**递归跑到一半时，调用栈里每一层到底停在哪一行。**

This is a note from reviewing LeetCode 104. The code is only four lines. What I wanted to see clearly was this: **halfway through the recursion, which line is each frame on the call stack paused at?**

一句话总结本质：

> 一个节点卡在 A 还是卡在 B，只取决于它**当前在等哪个孩子**。调用栈不在乎是哪种卡点，只是一层层地压进去、弹出来。

> Whether a node is paused at A or at B depends only on **which child it is waiting for right now**. The call stack doesn't care which kind of pause it is. It just pushes frames on and pops them off.

## 一、代码和两个卡点 · The Code and Its Two Pause Points

```python
def maxDepth(node):
    if not node: return 0
    left  = maxDepth(node.left)    # 卡点 A / pause point A
    right = maxDepth(node.right)   # 卡点 B / pause point B
    return max(left, right) + 1
```

- **卡点 A**：执行到 `maxDepth(node.left)` 时，当前这一层停住，等左子树把答案算完。
- **卡点 B**：左边回来以后，执行到 `maxDepth(node.right)`，当前这一层又停住，等右子树。
- 两个卡点都过了，才走到 `return`，这一层才弹出栈。

- **Pause point A**: when the frame reaches `maxDepth(node.left)`, it stops and waits for the left subtree to finish.
- **Pause point B**: once the left side is back, the frame reaches `maxDepth(node.right)` and stops again, this time waiting for the right subtree.
- Only after both pause points does it reach `return`, and only then is the frame popped.

## 二、这次的树 · This Tree

```text
            1
          /   \
         2     3
        /
       4
        \
         5
          \
           6
```

根节点先往左走两层（1 → 2 → 4），然后从 4 开始往右再走两层（4 → 5 → 6）。也就是说，**卡点 B 的嵌套，藏在卡点 A 的嵌套里面**。

From the root, the path goes left two levels (1 → 2 → 4), then from 4 it goes right two more levels (4 → 5 → 6). In other words, **the nesting at pause point B is hidden inside the nesting at pause point A**.

## 三、逐步图解（可以点）· Step-Through Visualizer

点 **Next ▶** 一步步走，或点 **▶ Play** 自动播放；点 **⤓ 最深时刻** 直接跳到栈最深的那一步（也可以点一下图解区域后用键盘 ← →）。紫色是正在执行的那一层；**蓝圈 = 卡在 A**（等左孩子），**橙圈 = 卡在 B**（等右孩子），连着的那条边也会变色；绿色是已经返回的节点，↑ 后面是它的返回值。右边的调用栈上面是栈顶。

Click **Next ▶** to step through, or **▶ Play** to auto-play. Click **⤓ deepest** to jump straight to the step where the stack is deepest (you can also click the visualizer and use the ← → keys). Purple is the frame that's running. **A blue ring means paused at A** (waiting on the left child), and **an orange ring means paused at B** (waiting on the right child). The edge to that child lights up in the same color. Green nodes have returned, and the number after ↑ is their return value. In the call stack panel, the top is the top of the stack.

{{< maxdepth-stack tree="1,2,3,4,null,null,null,null,5,null,6" >}}

## 四、重点看 maxDepth(4) · Focus on maxDepth(4)

- **它是从卡点 A 一路钻下来的**：1 卡在 A → 2 卡在 A → 进入 4。
  **It was reached by diving down through A**: 1 pauses at A → 2 pauses at A → enter 4.
- **但到了 4 之后，深的部分在右边**：4 的卡点 A 调用的是 None，马上返回 0；卡点 B 才是真正深的地方，要往下钻 5 → 6 两层。
  **But below 4, the deep part is on the right.** At its pause point A, 4 calls None, which returns 0 right away. Pause point B is where the depth really is: it has to dive two more levels, 5 → 6.
- **最深的那一刻**，调用栈里压着 **1（卡在 A）、2（卡在 A）、4（卡在 B）、5（卡在 B）、6（卡在 A）、None** 六层。A 和 B 两种卡点混在同一个栈里。
  **At the deepest moment**, there are six frames on the stack: **1 (at A), 2 (at A), 4 (at B), 5 (at B), 6 (at A), None**. Both kinds of pause point sit in the same stack.

```text
栈顶 top →  maxDepth(None)   return 0
            maxDepth(6)      卡在 A · 等左孩子 None
            maxDepth(5)      卡在 B · 等右孩子 6
            maxDepth(4)      卡在 B · 等右孩子 5
            maxDepth(2)      卡在 A · 等左孩子 4
栈底 bottom maxDepth(1)      卡在 A · 等左孩子 2
```

## 五、答案一层层往回传 · The Answer Travels Back Up

```text
6 返回 1  →  5 返回 2  →  4 返回 3  →  2 返回 4  →  1 拿到 left = 4
6 returns 1 → 5 returns 2 → 4 returns 3 → 2 returns 4 → 1 gets left = 4
```

这时节点 1 才终于从卡点 A 恢复，去执行它自己的卡点 B（节点 3，很快返回 1），最后 `return max(4, 1) + 1 = 5`。

Only now does node 1 finally resume from pause point A. It moves on to its own pause point B (node 3, which quickly returns 1), and finally `return max(4, 1) + 1 = 5`.

注意 1 卡在 A 的时间有多长：从第一步一直到 2 返回为止，整棵左子树（包括 4 下面那一串卡在 B 的帧）都是在 1 的卡点 A「里面」发生的。

Notice how long node 1 stays paused at A: from the very first step until 2 returns. The whole left subtree, including the chain of frames paused at B under 4, happens "inside" node 1's pause point A.

## 六、易错点 · Common Mistakes

1. **「卡在 A」不代表整条路径都往左**。4 是从左边进来的，但它自己的深度全在右边。每个节点只看自己当前在等哪个孩子。
   **"Paused at A" doesn't mean the whole path goes left.** Node 4 was entered from the left, yet all of its own depth is on the right. Each node only cares about which child it is waiting for right now.
2. **栈里的顺序就是从根往下的那条路径**。最深时刻的 6 层正好是 1 → 2 → 4 → 5 → 6 → None，每一层的卡点说明它往哪个方向走了一步。
   **The stack order is exactly the path from the root down.** The six frames at the deepest moment are 1 → 2 → 4 → 5 → 6 → None, and each frame's pause point tells you which way that step went.
3. **返回值要 +1**。None 返回 0，叶子 6 返回 `max(0, 0) + 1 = 1`，每往上一层加 1。
   **Don't forget the +1.** None returns 0, leaf 6 returns `max(0, 0) + 1 = 1`, and each level up adds 1.
4. **复杂度**：时间 $O(n)$，每个节点进出各一次；空间 $O(H)$，$H$ 是树高。这棵树 $H = 5$，算上 None 那一层，栈最深是 6 帧。
   **Complexity**: $O(n)$ time, since each node is entered and left once; $O(H)$ space, where $H$ is the tree height. Here $H = 5$, so counting the None call, the stack peaks at 6 frames.

想看「左 → 右 → 自己」这个顺序本身，可以看之前那篇：[二叉树递归调用顺序学习笔记](/posts/2026-10-10-tree-recursion-order/)。

For the "left → right → self" order itself, see the earlier post: [Binary tree recursion order](/posts/2026-10-10-tree-recursion-order/).
