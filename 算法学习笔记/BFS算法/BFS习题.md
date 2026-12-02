1. **[完全二叉树插入器](https://leetcode.cn/problems/complete-binary-tree-inserter/description/)**
	- 我一开始想的是维护一个数组 `vector<TreeNode*>`，每次插入只需要在后面插入即可，父节点就是 `(index - 1) / 2` ，在初始化的时候把root进行层序遍历，所有的 TreeNode* 维护在数组里面，这样做的缺点是随着树的增大，数组中的节点数会越来越多，最后会变得数组十分庞大，太浪费空间，我觉得时间复杂度没啥问题，但是时间就是慢。
	- 我看了解法之后发现可以只维护最后可以插入的节点就可以，按优先级队首的就是最先可以插入的节点，如果左右节点都有了就出队，然后把新节点入队。
2. **[钥匙和房间](https://leetcode.cn/problems/keys-and-rooms/description/)**
	- 很容易，只需要维护一个flag代表，我这个房间是否进去过了。我们的队列里面的代表我们可以进入的房间。
3. **[最小基因库 ](https://leetcode.cn/problems/minimum-genetic-mutation/description/)**
	- 这里的思路：把每次选择之后的字符串当作节点，因为要找最短路径所以需要BFS算法，这里同样需要一个 findNext
	- 其他的需要注意的是：我们一开始用的是一个map代表是否遍历到过，并且代表是否在bank中
4. **[迷宫中里入口最近的地方](https://leetcode.cn/problems/nearest-exit-from-entrance-in-maze/description/)**
	- 这题也是典型的框架题目：只要理清楚存储的结构。
5. **[二进制矩阵的最短路径](https://leetcode.cn/problems/shortest-path-in-binary-matrix/description/)**
	- 依旧经典BFS，就当练手了
	- 这里需要注意：`for(auto i : x)` 这个在i十分复杂的时候效率会非常低，所以能不用就不用。
6. **[新鲜橘子的腐烂速度](https://leetcode.cn/problems/rotting-oranges/)**
	- 这个题不需要visited，具体原因我总结了一下：只要可以改变原数据结构的，也就是有方法让程序不走回头路的，就不需要visited。除此之外都需要visited。
	- 这个题BFS的起点是所有腐烂的橘子，所以我们需要初始入队是所有腐烂的橘子，此时我们可以维护两个值，代表所有橘子数和已经腐烂数，之后while结束之后就不需要再次遍历看是否有漏网之鱼了，这样会快很多。