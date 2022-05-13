## 分析

因为记忆化DFS比较重要，因此将其从dfs回溯单独拿出来写；它通过建立一个coach数组来记忆化存储，减少回溯的次数，降低时间复杂度;值得注意的是，这种记忆化DFS适用于部分有条件的的dfs,访问次数（资源消耗）有限制，一般的DFS是无法记忆化处理

重要点在于coach的赋值以及dfs的类型，是长度型，存在型还是数量型，其中coach和dfs是一个类型的；

其中对于右下访问类型和资源消耗型的记忆化dfs都可以使用dp解决

## 数量型 

## 模板
```java
    int[][] coach;
    int length;
    public int main() {
        coach=new int[][];
        for(int[] temp:coach) Arrays.fill(temp,-1);
        return dfs(fuel,start);
    }
    int dfs(){
        if(下标不符合) return 0;
        if(coach[][]!=-1) {
            return coach[][];
        }
        if(满足条件){
          coach[][]=1;
          return 1;
        }
        int sum=0;
        for(int i=0;i<4;i++){
            sum=sum+dfs(fuel-temp,i);
        }
        coach[][]=sum;
        return sum;
    }
```

## 题目
 
[576. 出界的路径数](https://leetcode.cn/problems/out-of-boundary-paths/)

[638. 大礼包](https://leetcode.cn/problems/shopping-offers/) 全是自买和全是礼包之间的抉择

[1575. 统计所有可行路径](https://leetcode.cn/problems/count-all-possible-routes/) 

## 存在型 

## 模板
```java
    int leny,lenx;
    boolean[][][] coach;
    public boolean main() {
        coach=new boolean[leny][lenx][leny*lenx];
        return dfs(0,0,0);
    }
    boolean dfs(int y,int x,int left){
        if(不满足) return false;
        if(满足){
            if(left==0) return true;
            return false;
        }
        coach[y][x][left]=true;
        if(dfs(y+1,x,left)) return true;//或则for循环4个方向
        if(dfs(y,x+1,left)) return true;
        return false;
    }
}
```

## 题目

[2267. 检查是否有合法括号字符串路径](https://leetcode.cn/problems/check-if-there-is-a-valid-parentheses-string-path/)

## 长度型 

## 模板
```java
class Solution {
    int leny,lenx;
    int[][] coach;
    public int main() {
        leny=matrix.length;
        lenx=matrix[0].length;
        coach=new int[leny][lenx];
        for(int[] temp:coach) Arrays.fill(temp,-1);
        int ans=0;
        for(int i=0;i<leny;i++){
            for(int j=0;j<lenx;j++){
                ans=Math.max(ans,dfs(i,j,-1));
            }
        }
        return ans;
    }
    int dfs(int y,int x){
        if(y<0||y==leny||x<0||x==lenx) return 0;
        if(coach[y][x]!=-1) return coach[y][x];
        int sum=0;
        sum=Math.max(dfs(y+1,x)+1,sum);//长度型的精髓在于这个+1
        sum=Math.max(dfs(y-1,x)+1,sum);
        sum=Math.max(dfs(y,x+1)+1,sum);
        sum=Math.max(dfs(y,x-1)+1,sum);
        coach[y][x]=sum;
        return sum;
    }
}
```

## 题目

[329. 矩阵中的最长递增路径](https://leetcode.cn/problems/longest-increasing-path-in-a-matrix/submissions/)