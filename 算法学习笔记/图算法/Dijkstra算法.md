## 原理与实现

总体的原则是 BFS + 贪心
- 需要一个State数据结构：记录节点的ID；此种路径下起点到达该节点的距离curDist。
- 需要一个优先级队列：用来放State结构，记录当前走在最前的节点，按照最小的路径排序的。
- 需要一个distTo数组：记录当目前为止，到达每个节点的最短路径，id->dist映射。这个是不断更新的
之后就是开始BFS算法：首先需要把所有节点的distTo设置为无穷大，之后把起点 State 的curDist设置为0；将起点入队，开始while；取出队首的state元素，根据ID找到此时到这个点的最短距离distTo[id]，和此时的curDist比较，如果distTo比此时的小，说明之前已经有一个比你更近的路到达了这里，不需要再次操作，直接出队就好(为什么会有这一步：是因为我们每次其实根据邻居算出更短的路径之后，应该更新队列中对应id的路径，但是我们没有这个API，所以索性让他就直接入队，之后加一次判断)；反之，开始遍历邻居，如果按照该路径算出的距离，比distTo中的小，那就把这个包装一下入队，更新对应的distTo，如果大说明这个路径不好，不需要操作。
```
//代码如下
class State{
public:
	int id;
	int curDist;
	State(int n, ind d):id(n),curDist(d){};
}

struct Compare{
	bool operator()(const State& a, const State& b){
		return a.curDist > b.curDist;
	}
}

vector<int> dijkstra(Graph& graph, int src){
	vector<int> distTo(graph.size(), INT_MAX);
	priority_queue<State, vector<State>, Compare> q;
	
	distTo[src] = 0;
	q.emplace(src, 0);
	
	while(!q.empty()){
		int id = q.front().id;
		int curDist = q.front().curDist;
		
		if(distTo[id] < curDist) continue;
		
		for(const Edge& e : graph.neighbors(curNode)){
			int nextId = e.to;
			int nextDist = curDist + e.wright;
			
			if(distTo[nextId] <= nextDist) continue;
			
			q.emplace(nextid, nextDist);
			distTo[nextid] = nextDist;
		}
	}
	
	return distTo;
}
```
## 时间复杂度分析

假设输入的图结构有 V 个节点，E 条边。优先级队列中存储的元素最多有几个：因为我们采用的是二叉堆实现的优先级队列，无法直接修改最小值，所以我们队列中会有重复，重复多少嘞，其实是和边的条数相关的，所以优先级队列的规模最大是O(E)，每次出队入队操作的复杂度是O(logE)，所以最终是O(ElogE)，空间复杂度是O(V + E)。

PS：遇到题目让你计算点对点的只需要增加以下代码即可：
```
// 节点出队时进行判断，遇到终点时直接返回
        if (curNode == dst) {
            return curDistFromStart;
        }
```
## 带限制的Dijkstra算法

刚刚没有规定最短路径要经过几条边，现在增加限制：最短路径至多可以经过k条边；此时代码需要稍微调整一下：
1. State 中增加字段，从起点到这个节点的此时经过的边数；
2. distTo 变成二维数组，distTo[ i ]  [ j ] 代表了从起点到i节点经过j条边的最小路径；
3. 再出入队判断的时候增加边数的限制；
```
// 若已超过 k 条边，或无法优化路径权重和，直接跳过，这是入队的时候的判断
if (nextEdges > k 
	|| distTo[nextId][nextEdges]<= nextDist) {
	continue;
	}

//出队时候的判断

if (distTo[curId][curEdges] < curDist) {
            continue;
        }
```
## 经典习题

1. **[网络延迟时间](https://leetcode.cn/problems/network-delay-time/)**
	- 就是把上面的Dijkstra的算法再来一次，只是最后需要判断一下是不是每个节点都去过了。
2. **[最小体力问题](https://leetcode.cn/problems/path-with-minimum-effort/description/)**
	- 这个题是方格坐标图中的找最短路径的题目，所以我们需要更新了State的定义，id变成了横坐标（row）和纵坐标（col），curDist到这个节点的时候之前消耗的最大体力
	- 我们还需要一个新的函数用来找上下左右邻居坐标的函数，就是判断坐标是否越界，挨个判断四个方向。
	- 不同的是，这个是点对点的，在遍历邻居之前需要判断，如果到了右下角这个点直接返回此时的distTo就可以了。还有一个不同的点是：在更新curDist的时候，一定要判断谁大取谁（因为此时curDist的定义和之前不同了）。
	- 这里我们需要理清楚一下这个 `priority_queue` 里面的比较函数的定义：
 ```
 // 优先级队列中传进来的一定是需要定义过比较函数的(<)
 // 默认应该是按从大到小的顺序，所以我们自定义操作符<，我们希望的是按照从小到大，所以里面是>
 struct State{
	 int id;
	 int curDist;
	 State(int i, int c):id(i),curDist(c){};
	 bool operator<(const State& a) const{
		 return curDist > a.curDist;
	 }
 };
 
 priority_queue<State> q;
 
 //也可以换个写法
  struct State{
	 int id;
	 int curDist;
	 State(int i, int c):id(i),curDist(c){};
	 bool operator>(const State& a) const{
		 return curDist > a.curDist;
	 }
 };
 
 priority_queue<State, vector<State>, greater(State)> q;
 ```
1. **[概率最大问题](https://leetcode.cn/problems/path-with-maximum-probability)**
	- Dijkstra 适用于随着边的增加所求值不断增加，不会减少，此时可以求最小权重。（符合贪心的条件）
	- Dijkstra 肯定也适用于随着边的增加所求值不断减小，不会增加，此时可以求最大概率。和上面的代码一模一样，只是需要改一下判断条件即可；
	- 无向图一定要把边的两端都加进去。
	- 一定记得在循环里pop出来已经处理过的。
2. **[最小代价问题](https://leetcode.cn/problems/minimum-cost-to-make-at-least-one-valid-path-in-a-grid/description/)**
	- 这个其实把正确的方向权重看为0，错误的方向权重看为1；
	- 这样一来就又可以使用 Dijkstra 算法了；
3. **[K站中转最短航班](https://leetcode.cn/problems/cheapest-flights-within-k-stops/description/)**
	- 带限制的要在State中加上一个字段，EdgeFromStart代表带着个节点经过了几条边
	- 要把distTo换成二维数组，代表到达 i 点经过了 j 条边的代价是多少
	- 还需要注意这个题k是中转站，所以最多可以经过 k + 1条边，所以初始的时候要变成 k+2的长度。判断也是和 k + 1判断。