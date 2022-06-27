## 模板
它和贪心中的区间贪心是非常相似的，只不过一个是取一个区间的最大值，而DP-时间序列则是求累计和
```java
    int[][] dp=new int[len+1][2];
    Arrays.sort(events,(a,b)->a[1]-b[1]);//结束时间排序
    for(int i=1;i<nums.length;i++){
           int start=,end=;
           while(left<right)//二分求目标
           if()检查下标是否越界
           dp[][]//取和不取
      }
``` 

## 题目

[1235. 规划兼职工作](https://leetcode-cn.com/problems/maximum-profit-in-job-scheduling/)

[1751. 最多可以参加的会议数目 II](https://leetcode-cn.com/problems/maximum-number-of-events-that-can-be-attended-ii/)

[2008. 出租车的最大盈利](https://leetcode-cn.com/problems/maximum-earnings-from-taxi/)

[2054. 两个最好的不重叠活动](https://leetcode-cn.com/problems/two-best-non-overlapping-events/)