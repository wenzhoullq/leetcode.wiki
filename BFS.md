# 关键词

最少；最多；多个状态（相同步数不同状态时不一样的）

## 无多状态BFS

## 分析

最为简单的BFS，但是需要注意的是，最多和最少的思路不一样，最多是终点出发探索所有的可能的出发点；最少是出发点最早发现可能的终点

## 题目

[127. 单词接龙](https://leetcode-cn.com/problems/word-ladder/)

[297. 二叉树的序列化与反序列化](https://leetcode-cn.com/problems/serialize-and-deserialize-binary-tree/)

[397. 整数替换](https://leetcode-cn.com/problems/integer-replacement/)

[429. N 叉树的层序遍历](https://leetcode-cn.com/problems/n-ary-tree-level-order-traversal/)

[690. 员工的重要性](https://leetcode-cn.com/problems/employee-importance/)
 
[773. 滑动谜题](https://leetcode-cn.com/problems/sliding-puzzle/)

[1036. 逃离大迷宫](https://leetcode-cn.com/problems/escape-a-large-maze/)//值得注意的是，因为区域过大，不能使用visit[][]，需要使用hash算法的HashSet来替代，然后通过访问的格子数来确定是否被封锁

[1609. 奇偶树](https://leetcode-cn.com/problems/even-odd-tree/)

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

## BFS+XX

## 分析

考察两个以上的知识点，BFS+别的知识点

## 题目

[778. 水位上升的泳池中游泳](https://leetcode-cn.com/problems/swim-in-rising-water/)

## Dijkstra

当lenthy和lenthx的长度较大，如1e5时，并且存在着第三个状况，考虑使用Dijkstra；

Dijkstra的本质是一个优先队列记录坐标来满足贪心，dj的贪心只能记录**一个值**，如果存在两个值，那么不是dj；

用dp记录值，每次取都是取dp最小值,这样保证达到目标后是最小值。

DJ算法改模板的两行代码即可

## 模板
```java
 int leny=grid.length,lenx=grid[0].length;
        int[][] direct={{0,1},{0,-1},{1,0},{-1,0}},
        dp=new int[leny][lenx];
        dp[0][0]=grid[0][0];//这里是修改点
        boolean[][] visit=new boolean[leny][lenx];
        Queue<int[]> q=new PriorityQueue<>((a,b)->dp[a[0]][a[1]]-dp[b[0]][b[1]]);
        q.add(new int[]{0,0});
        while(!q.isEmpty()){
            int[] temp=q.poll();
            int y=temp[0],x=temp[1];
            if(y==leny-1&&x==lenx-1) return dp[y][x];
            for(int[] dir:direct){
                int yy=y+dir[0],xx=x+dir[1];
                if(yy<0||yy==leny||xx<0||xx==lenx||visit[yy][xx]) continue;
                visit[yy][xx]=true;//因为贪心的缘故，第一次访问的必定是最小值，所以直接设置为true即可
                dp[yy][xx]=;//dj算法的核心在于这里，dp的计算是关键
                q.add(new int[]{yy,xx});
            }
        }
        return 0;
```

## 题目

[778. 水位上升的泳池中游泳](https://leetcode.cn/problems/swim-in-rising-water/)

[6081. 到达角落需要移除障碍物的最小数目](https://leetcode.cn/problems/minimum-obstacle-removal-to-reach-corner/)

## 构图+BFS

## 分析
难点在于构图,如果当点数过多（如100000），则此时不能用邻接表和邻接矩阵，得用类似于克鲁斯卡尔算法德思想去构造

## 题目
[815. 公交路线](https://leetcode-cn.com/problems/bus-routes/) 难点在于**构图**，因为很容易出稀疏矩阵，因此用路线当作对象，然后遍历访问，**对访问过的点和路线进行删除做到枝剪**