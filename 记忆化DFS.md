## 分析

因为记忆化DFS比较重要，因此将其从dfs回溯单独拿出来写；它通过建立一个coach数组来记忆化存储，减少回溯的次数，降低时间复杂度;值得注意的是，这种记忆化的coach是只在乎后续内容，**至于前面的内容如何是不会加入到coach中的，并且前面的内容不会影响后续dfs**，因此在dfs的过程中，很多都是**空值(如0,new )**去当参数。

重要点在于coach的构造，可能涉及压缩算法，可能涉及字符串的拼接，可能涉及三维，以及dfs的类型的判断，是长度型，存在型还是数量型，**其中coach和dfs是一个类型的,而dfs和主函数是一个类型**；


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

## 题目

[139. 单词拆分](https://leetcode.cn/problems/word-break/)

[2267. 检查是否有合法括号字符串路径](https://leetcode.cn/problems/check-if-there-is-a-valid-parentheses-string-path/)

## 长度型 

## 模板
```java
    int dfs(int index){
        //如果coach被访问过，返回访问值
        //如果到边缘，边缘处理
        int sum=0;
        for(int i=index,i<len;i++)
        sum=Math.max(dfs()+1,sum);//长度型的精髓在于这个+1
        //coach赋值
        return sum;
    }
```

## 题目

[397. 整数替换](https://leetcode.cn/problems/integer-replacement/)

[329. 矩阵中的最长递增路径](https://leetcode.cn/problems/longest-increasing-path-in-a-matrix/submissions/)

[1387. 将整数按权重排序](https://leetcode.cn/problems/sort-integers-by-the-power-value/submissions/)

## 字符串型

## 题目

[140. 单词拆分 II](https://leetcode.cn/problems/word-break-ii/)

## 构造树

## 题目

[894. 所有可能的满二叉树](https://leetcode.cn/problems/all-possible-full-binary-trees/submissions/) 难点在于构造树，根据题目要求，节点的选择比较值得思考