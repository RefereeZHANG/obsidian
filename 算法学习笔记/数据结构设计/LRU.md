 LRU (Least Recently Used) 是把最近使用过的数据看做有用的，把最近没使用过的看做没用的，要替换掉。
 
[ **LRU：**](https://leetcode.cn/problems/lru-cache/description/)
 1. cache中的元素必须有时序
 2. get和put时间复杂度O(1)
 3. 只要访问cache中的元素，就必须把他放到最新
**对应的解决方法：**
- 使用双向链表，最新的插入到最后，最前面的代表着最老
- 需要一个哈希表，使得get的复杂度是O(1)；双向链表可以保证put时间复杂度是O(1)；
- 这需要可以双向链表可以删除指定的Node，如果超出空间可以删除第一个节点。
**对应的数据结构：**
- 需要一个Node，包含key，value，next，prev
- 需要一个DoubleList，包含head，tail，size，三个函数：删除第一个元素，删除指定节点（传入的是一个Node*），尾部插入节点（传入的是一个Node*），注意更新size。
- 需要LRUCache，包含DoubleList，unordered_map<int, Node*>，size。
- **get函数：** 如果map中找不到这个key，直接返回-1；如果找到了这个key，那么把这个Node* 取出来，双向链表里删掉这个Node，重新插入尾部。这样做不需要修改map的对应值，因为`Node* m = n;` 这个式子中m,n指向同一个地方。
- **put函数：** 如果map中找到这个key，把这个Node* 取出来，双向链表里删掉这个Node，更新val，重新插入尾部；如果map中找不到这个key，直接在尾部插入一个新的，之后判断是否超过容量，超过就删掉第一个节点，**同时删掉map中的对应关系**（用**erase(key)** 函数）




