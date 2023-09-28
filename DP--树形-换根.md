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





