## 分析

背包问题的核心是，对每一个品种，在**资源个数**和**背包体积**的约束下进行，先对品种进行遍历，再对背包体积进行遍历，然后根据资源的约束方式，选择遍历的方式,其中资源的约束既有背包体积（手里的钱）的约束，还有资源个数的约束。

核心的转移方程是： `dp[i][j]=dp[i-1][j](截至品种i-1的所拥有的，其中不加入品种i)+(这里的+不一定是+，可能是||操作)dp[i-1][j-v](截至i-1品种+i品种的);`，同时我们能看出这么一种思想：类同于股票题，是选择（买）和不选择（不买）之间的转移方程；

于是出题就出现了这样思考方式：**品种的遍历**可以是出题点;**资源的限制**是出题点:**资源的限制直接决定了买的方式：资源无限是完全背包问题，资源有限是01背包问题，资源无限的完全背包问题的选择，完全背包+01背包的混合**；加不加入dp[i-1][j]的出题点；再增加一个附加值价值是出题点；

## 关键词

组合数，方案数，背包是对组合数的计算

## 统一模板
```java
      int[][] dp=new int[k][v+1];//i是品种数，j是背包体积数
      for(int i=0;i<j;i++) dp[0][nums[0]];//对第一个品种数进行初始化
      for(int j=0;i<j;j++) dp[j][0];对0体积进行初始化
      for(int i=1;i<k;i++){//先对品种数进行遍历
          for(int j=1;j<=v;j++){//对于背包的体积进行遍历
            //根据题目类型进行操作
   }
}

```

## 01背包问题 

最简单

## 模板
```java
      int[][] dp=new int[k][v+1];//i是品种数，j是背包体积数
      for(int i=0;i<j;i++) dp[0][nums[0]];//对第一个品种数进行初始化
      for(int j=0;i<j;j++) dp[i][0];对0体积进行初始化
      for(int i=1;i<k;i++){//先对品种数进行遍历
          for(int j=1;j<=v;j++){//对于背包的体积进行遍历
            dp[i][j]+=dp[i-1][j];//对截至品种i-1的所拥有的，其中不加入品种i的计算
            if(j<nums[i]) continue;//排除不符合的
            dp[i][j]+=dp[i-1][j-nums[i]];//截至i-1品种+i品种的
     }
        return dp[i][j];
}

```


## 题目

(416. 分割等和子集)[https://leetcode.cn/problems/partition-equal-subset-sum/submissions/]

(1049. 最后一块石头的重量 II)[https://leetcode.cn/problems/last-stone-weight-ii/] 这题推出01背包问题的思路比较有意思，因为可以放回，所以我把分为两部分，一部分是小于一半中找到最大的，然后总量-小于一半的最大的*2即可

()[]

## 有限背包问题

## 模板

某些资源的个数是有限的

## 题目

## 完全背包问题

## 模板

资源是无限的
```java
      int[][] dp=new int[k][v+1];//i是品种数，j是背包体积数
      for(int i=0;i<j;i++) dp[0][nums[0]];//对第一个品种数进行初始化
      for(int j=0;i<j;j++) dp[j][0];对0体积进行初始化
      for(int i=1;i<k;i++){//先对品种数进行遍历
          for(int j=1;j<=v;j++){//对于背包的体积进行遍历
            dp[i][j]+=dp[i-1][j];//截至i-1品种的，即不选择i品种
            if(j<nums[i]) continue;
            dp[i][j]+=dp[i][j-nums[i]];//本来应该是for(k=nums[i];k<=j;k++) dp[i][j]+=dp[i-1][k-nums[i]];(截至i-1品种+i品种的),但是这里因为在前面dp[i][j-nums[i]]已经完成这样的工作，因此可以直接选择它
           }
        }
```

## 题目

[322. 零钱兑换](https://leetcode.cn/problems/coin-change/)

[518. 零钱兑换 II](https://leetcode.cn/problems/coin-change-2/)

## 混合背包问题

部分资源是有限的，部分资源是无限的

## 品种遍历题

 主要在于品种的遍历以及对dp的设计

## 题目

[474. 一和零](https://leetcode.cn/problems/ones-and-zeroes/)

## 不加入dp[i-1][v]

不能加入原dp[i-1][v],即不能出现不要i品种只要截止i-1的，要分析出这一点，并且对于这种的话dp[i][0]就不需要赋值初始化了

## 题目

[494. 目标和](https://leetcode.cn/problems/target-sum/)

[1155. 掷骰子的N种方法](https://leetcode.cn/problems/number-of-dice-rolls-with-target-sum/)

## 附加价值