## 模板
* 模板一

```java
        List<Integer> ans=new ArrayList<>();
        Queue<TreeNode> q=new LinkedList<>();
        if(root!=null) q.add(root);
        while(!q.isEmpty()){
            int size=q.size();
            int max=Integer.MIN_VALUE;
            for(int i=0;i<size;i++){
                TreeNode temp=q.poll();
                if(max<temp.val) max=temp.val;
                if(temp.left!=null) q.add(temp.left);
                if(temp.right!=null) q.add(temp.right);
            }
            ans.add(max);
        }
        return ans;

```
* 模板二

```java
int bfs(int starty,int startx,int target){
        if(matrix[starty][startx]==target) return 0;
        Queue<int[]> q=new LinkedList<>();
        boolean[][] visit=new boolean[leny][lenx];
        q.add(new int[]{starty,startx});
        visit[starty][startx]=true;
        int ans=0;
        while(!q.isEmpty()){
            int size=q.size();
            for(int i=0;i<size;i++){
                int[] temp=q.poll();
                int y=temp[0],x=temp[1];
                for(int[] dir:direct){
                    int yy=y+dir[0],xx=x+dir[1];
                    if(yy<0||xx<0||yy==leny||xx==lenx||visit[yy][xx]||matrix[yy][xx]==0) continue;
                    visit[yy][xx]=true;
                    if(matrix[yy][xx]==target) return ans+1;
                    q.add(new int[]{yy,xx});
                }
            }
            ans++;
        }
        return -1;
    }
```
## 分析
模板一适合于**树的层次遍历**，模板二适合于**图的遍历**，并且模板二因为枝剪，**它的时间复杂度远低于模板一**

## 树的层次遍历

最简单的BFS

## 题目

[101. 对称二叉树](https://leetcode.cn/problems/symmetric-tree/)

[102. 二叉树的层序遍历](https://leetcode.cn/problems/binary-tree-level-order-traversal/)

[103. 二叉树的锯齿形层序遍历](https://leetcode.cn/problems/binary-tree-zigzag-level-order-traversal/)

[104. 二叉树的最大深度](https://leetcode.cn/problems/maximum-depth-of-binary-tree/)

[107. 二叉树的层序遍历 II](https://leetcode.cn/problems/binary-tree-level-order-traversal-ii/)

[116. 填充每个节点的下一个右侧节点指针](https://leetcode.cn/problems/populating-next-right-pointers-in-each-node/)

[117. 填充每个节点的下一个右侧节点指针 II](https://leetcode.cn/problems/populating-next-right-pointers-in-each-node-ii/)

[199. 二叉树的右视图](https://leetcode.cn/problems/binary-tree-right-side-view/)

[226. 翻转二叉树](https://leetcode.cn/problems/invert-binary-tree/)

[297. 二叉树的序列化与反序列化](https://leetcode.cn/problems/serialize-and-deserialize-binary-tree/)

[404. 左叶子之和](https://leetcode.cn/problems/sum-of-left-leaves/)

[429. N 叉树的层序遍历](https://leetcode-cn.com/problems/n-ary-tree-level-order-traversal/)

[449. 序列化和反序列化二叉搜索树](https://leetcode.cn/problems/serialize-and-deserialize-bst/)

[513. 找树左下角的值](https://leetcode.cn/problems/find-bottom-left-tree-value/)

[515. 在每个树行中找最大值](https://leetcode.cn/problems/find-largest-value-in-each-tree-row/)

[623. 在二叉树中增加一行](https://leetcode.cn/problems/add-one-row-to-tree/)

[637. 二叉树的层平均值](https://leetcode.cn/problems/average-of-levels-in-binary-tree/)

[1609. 奇偶树](https://leetcode-cn.com/problems/even-odd-tree/)

## 拓扑排序

入度问题

## 题目

[207. 课程表](https://leetcode.cn/problems/course-schedule/)

[210. 课程表 II](https://leetcode.cn/problems/course-schedule-ii/)

## 无多状态BFS

最为简单的BFS，但是需要注意的是，最多和最少的思路不一样，最多是终点出发探索所有的可能的出发点；最少是出发点最早发现可能的终点

## 题目


[126. 单词接龙 II](https://leetcode.cn/problems/word-ladder-ii/)

[127. 单词接龙](https://leetcode-cn.com/problems/word-ladder/)

[297. 二叉树的序列化与反序列化](https://leetcode-cn.com/problems/serialize-and-deserialize-binary-tree/)

[397. 整数替换](https://leetcode-cn.com/problems/integer-replacement/)

[433. 最小基因变化](https://leetcode.cn/problems/minimum-genetic-mutation/)

[690. 员工的重要性](https://leetcode-cn.com/problems/employee-importance/)

[733. 图像渲染](https://leetcode.cn/problems/flood-fill/)
 
[773. 滑动谜题](https://leetcode-cn.com/problems/sliding-puzzle/)

[1036. 逃离大迷宫](https://leetcode-cn.com/problems/escape-a-large-maze/)//值得注意的是，因为区域过大，不能使用visit[][]，需要使用hash算法的HashSet来替代，然后通过访问的格子数来确定是否被封锁



## 多状态BFS

## 分析

重点在于类的设计和**状态的变化**，甚至某些题会有时间的考虑

## 题目

[403. 青蛙过河](https://leetcode-cn.com/problems/frog-jump/)

[488. 祖玛游戏](https://leetcode-cn.com/problems/zuma-game/)

[838. 推多米诺](https://leetcode-cn.com/problems/push-dominoes/submissions/)（多米诺类会考虑到时间问题，在新的状态下不急于加入Q，而是将加入一个暂时队列，如果两次受力则去除）

[909. 蛇梯棋](https://leetcode-cn.com/problems/snakes-and-ladders/)

## 多源BFS

## 分析

多源BFS关键词是最多

## 题目

[1162. 地图分析](https://leetcode-cn.com/problems/as-far-from-land-as-possible/)

[1765. 地图中的最高点](https://leetcode-cn.com/problems/map-of-highest-peak/)

## XX+BFS

## 分析

xx是别的算法，BFS是用来找那个最小路径

## 题目

[675. 为高尔夫比赛砍树](https://leetcode.cn/problems/cut-off-trees-for-golf-event/)

[778. 水位上升的泳池中游泳](https://leetcode-cn.com/problems/swim-in-rising-water/)

## Dijkstra（优先队列）

## 带权的最小路径 (spfa)

改一行代码即可，经典模板,适合单源并且是坐标（0，0）到（m-1,n-1）的最小权重路径和

## 模板
```java
 int leny=grid.length,lenx=grid[0].length;
        int[][] direct={{0,1},{0,-1},{1,0},{-1,0}},
        dp=new int[leny][lenx];
        for(int i=0;i<leny;i++) Arrays.fill(dp[i],Integer.MAX_VALUE);
        dp[0][0]=0;
        Queue<int[]> q=new PriorityQueue<>((a,b)->dp[a[0]][a[1]]-dp[b[0]][b[1]]);
        q.add(new int[]{0,0});
        while(!q.isEmpty()){
            int[] temp=q.poll();
            int y=temp[0],x=temp[1];
            for(int[] dir:direct){
                int yy=y+dir[0],xx=x+dir[1];
                if(yy<0||yy==leny||xx<0||xx==lenx) continue;
                int t=Math.max(dp[y][x],);//改这里即可
                if(t>=dp[yy][xx]) continue;
                dp[yy][xx]=t;
                q.add(new int[]{yy,xx});
            }
        }
        return dp[leny-1][lenx-1];
```

## 题目

[778. 水位上升的泳池中游泳](https://leetcode.cn/problems/swim-in-rising-water/)

[1631. 最小体力消耗路径](https://leetcode.cn/problems/path-with-minimum-effort/)

[6081. 到达角落需要移除障碍物的最小数目](https://leetcode.cn/problems/minimum-obstacle-removal-to-reach-corner/)

## 

优先队列，每个节点只能浇一次，并且只能由最小值进行浇灌

## 题目

[407. 接雨水 II](https://leetcode.cn/problems/trapping-rain-water-ii/)



## 构图+BFS

## 分析
难点在于构图,如果当点数过多（如100000），则此时不能用邻接表和邻接矩阵，得用类似于克鲁斯卡尔算法德思想去构造

## 题目
[815. 公交路线](https://leetcode-cn.com/problems/bus-routes/) 难点在于**构图**，因为很容易出稀疏矩阵，因此用路线当作对象，然后遍历访问，**对访问过的点和路线进行删除做到枝剪**