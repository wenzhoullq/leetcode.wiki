## 二叉树形DP
```java
int[] ans = new int[2];//0是取,1是不取
ans[0] = root.val + left[1] + right[1];
ans[1] = Math.max(left[0],left[1])+Math.max(right[0],right[1]);
```
## 题目

[124. 二叉树中的最大路径和](https://leetcode.cn/problems/binary-tree-maximum-path-sum/)

[337. 打家劫舍 III](https://leetcode.cn/problems/house-robber-iii/)

[没有上司的舞会](https://www.luogu.com.cn/problem/P1352)

[968. 监控二叉树](https://leetcode.cn/problems/binary-tree-cameras/)

## 建图树形DP

```java
    List<Integer>[] list ;
    public int longestPath(int[] parent, String s) {
        this.parent = parent;
        str = s.toCharArray();
        n = parent.length;
        list = new List[n];
        Arrays.fill(list,e->new LinkedList<>());
        for(){//建图
            int x , y;
            list[x].add(y)
            list[y].add(x);
        }
       int[] ans =  dfs(0,-1);
        return Math.min/max(ans[0],ans[1]);
    }
    int[] dfs(int cur,int fa){
        for(int son :list[cur]){
            if(fa==son) continue;
            int[] c = dfs(son,cur);
            //如果是类似于树的直径的,那么ans需要在这里比较
            get += c[1];
            notget +=Math.min/max(c[0],c[1]);
        }
        ans[0] = get;
        ans[1] = notget; 
        return ans;
    }

```
## 题目

[1377. T 秒后青蛙的位置](https://leetcode.cn/problems/frog-position-after-t-seconds/)

[2646. 最小化旅行的价格总和](https://leetcode.cn/problems/minimize-the-total-price-of-the-trips/)

[6294. 最大价值和与最小价值和的差值](https://leetcode.cn/problems/difference-between-maximum-and-minimum-price-sum/)

[2246. 相邻字符不同的最长路径](https://leetcode.cn/problems/longest-path-with-different-adjacent-characters/)

# 换根DP

[灵神讲的很清楚](https://leetcode.cn/problems/sum-of-distances-in-tree/solutions/2345592/tu-jie-yi-zhang-tu-miao-dong-huan-gen-dp-6bgb/)

核心思想:

两次dfs,最后时间复杂度为O(2n)

第一次dfs,需要不断对ans[0]进行更新,并且第一次dfs是后序遍历

第二次dfs,是对ans[son] = ans[cur] + 相关,并且第二次dfs是先序遍历

## 单点距离
down1[i]是点i往下的最大值,**不包括点i**,down2[i]是点i往下的第二大值,**不包括点i**,up[i]是i点往上的距离,其中down[]都是在dfs1中更新，up[]都是在dfs2中更新
```java
 //int[] up ,down1,down2 ;//
 //初始化

    int[] ans,size;
    int n;
    List<Integer>[] list;
    public int[] sumOfDistancesInTree(int n, int[][] edges) {
        this.list = new List[n];
        this.ans = new int[n];
        this.size = new int[n];
        this.n = n;
        Arrays.setAll(list,e->new LinkedList<>());
        for(int[] edge:edges){
            int y = edge[0],x= edge[1];
            list[y].add(x);
            list[x].add(y);
        }
        dfs(-1,0,0);
        reroot(-1,0);
        return ans;
    }
    void dfs(int fa,int cur,int deep){
        ans[0]+=deep;
        size[cur] = 1;//额外维护的
        for(int son:list[cur]){
            if(son == fa) continue;
            dfs(cur,son,deep+1);//后续遍历
            size[cur]+= size[son];
        }
    }
    void reroot(int fa, int cur){
        for(int son:list[cur]){
            if(son == fa) continue;
            ans[son] =  ans[cur] + 相关数据;
           reroot(cur,son);
        }
    }
```
* 题目

[310. 最小高度树](https://leetcode.cn/problems/minimum-height-trees/)

[2538. 最大价值和与最小价值和的差值](https://leetcode.cn/problems/difference-between-maximum-and-minimum-price-sum/)

[F - Expensive Expense-灵茶-2023.1.19](https://atcoder.jp/contests/abc222/tasks/abc222_f)

## 总距离

总距离指的是连通图中除点i以外,剩余点到该点的距离之和,和点数挂钩
在一个图中，如果别的点到root的总距离为n，那么图中的任意一点i和除了它以外的全部点到该点i的距离相等（自反性）
在一个连通图中，一共有n个点,如果增加一个点,那么总距离就增加n

* 题目

[834. 树中距离之和](https://leetcode.cn/problems/sum-of-distances-in-tree/)
