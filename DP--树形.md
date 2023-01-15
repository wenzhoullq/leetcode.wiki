## 二叉树形DP
二叉树形DP是后序遍历从底部到顶返回，难的在于对状态的设计

## 题目

[124. 二叉树中的最大路径和](https://leetcode.cn/problems/binary-tree-maximum-path-sum/)

[337. 打家劫舍 III](https://leetcode.cn/problems/house-robber-iii/)

[968. 监控二叉树](https://leetcode.cn/problems/binary-tree-cameras/)

## 无向图树形DP

```java
    int ans = 0,n;
    List<Integer>[] list ;
    char[] str;
    int[] parent;
    public int longestPath(int[] parent, String s) {
        this.parent = parent;
        str = s.toCharArray();
        n = parent.length;
        list = new List[n];
        for(int i = 0; i < n; i++) list[i] = new LinkedList<Integer>();
        for(){//建树
            list[].add()
            list[].add();
        }
        dfs(0,-1);
        return ans;
    }
    dfs(int cur,int fa){
        int max1 = 0, max2 = 0;
        for(int son :list[cur]){
            if(fa==son) continue;
            int c = dfs(son,cur);
            //处理
        }
        return ;
    }

```
## 题目

[6294. 最大价值和与最小价值和的差值](https://leetcode.cn/problems/difference-between-maximum-and-minimum-price-sum/)

[2246. 相邻字符不同的最长路径](https://leetcode.cn/problems/longest-path-with-different-adjacent-characters/)

# 换根DP

两次DFS,第一次DFS记录节点的个数和根的距离，第二次换根DP计算距离，和上一个根之间存在数学关系

## 题目

[310. 最小高度树](https://leetcode.cn/problems/minimum-height-trees/)

[834. 树中距离之和](https://leetcode.cn/problems/sum-of-distances-in-tree/)
