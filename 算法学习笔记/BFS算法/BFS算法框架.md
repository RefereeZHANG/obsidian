无论DFS还是BFS还是回溯算法，本质都是把问题抽象成一棵树或图，之后进行暴力穷举，所以穷举的本质就是对树进行遍历。**DFS和回溯是多叉树的递归遍历(适合找全部路径)，BFS本质是树的层序遍历（适合找最短路径，因为找到target就结束**）。
所有题目的解法都是，把问题抽象成图或者是树，之后进行BFS或者DFS的遍历。图和树唯一的区别是，图需要一个visited数组来防止走回头路，保证算法的可用性。
我认为BFS其实是把step当作前进的单位，只要找到目标，那么此时路径一定是最短的。DFS是把方向做为前进的单位，可以选择往哪里走，选完之后要一直选下去，所以它适合找所有路径。

---
### 算法框架
```
int bfs(const Graph& graph, int s, int target){
	vector<bool> visited;
	queue<int> q;
	q.push(s);
	visited[s] = true;
	
	int step = 0;
	while(!q.empty()){
		int sz = q.size();
		for(int i = 0; i < sz; ++i){
			int tmp = q.front();
			q.pop();
			if(tmp == target){
				return step;
			}
			
			for(int j : neighbor(tmp)){
				if(visited(j)) continue;
				q.push(j);
				visited[j] = true;
			}
		}
		step++;
	}
}
```

### 经典例题

1. **[滑动谜题](https://leetcode.cn/problems/sliding-puzzle/description/)**
	- 这个题目我一开始没有思路：我初始认为这已经是一个图，我只需要思考这个图怎么遍历，后来发现我错了，因为这个题是在交换，交换意味着图在改变，也就意味着我们的第一步抽象图或者树需要技巧，所以具体思路如下。
	- 我们把每次的交换结果做为一个节点，所以每个节点会有2-3个子节点，因为找最短路径所以采用BFS。![[Pasted image 20260905111814.png]]
	- 还有一个问题，二维数组无法加入到hash中，所以我们需要思考一个方法：把二维数组转化成string，外加一个交换列表，代表string中index对应的可以交换的index列表![[Pasted image 20260905112643.png]]
	- 之后就是简单的BFS的书写，一定要每次while中维护一个size。
2. **[打开转盘锁](https://leetcode.cn/problems/open-the-lock/description/)**
	- 构建树或者图：每个转盘的下一次的选择就是一个节点，因为要最小转过的次数，所以要使用BFS。
	- 其他的思路还是一样的，需要一个findNext的函数，输入这个节点的值，输出子节点的数组。
### 双向BFS优化

**前提：** 使用这种优化方式必须知道起点和终点，从起点和终点一起开始BFS，直到二者出现交集的时候停止。可以看看之前题目的优化： **[转盘锁的优化](https://leetcode.cn/problems/open-the-lock/submissions/746968418/)**

