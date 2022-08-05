# 分析
 这里的dp是开区间
```java
     for(i)//枚举区间长度
         for(j=i-1) //枚举区间起点  
           for(k=j-1)// 枚举区间中的点
```
# 取后无影响
取后无影响，那么起点和终点就是第二层循环的起点和长度
```java
 for(i)//枚举区间长度
    for(j=i-1) //枚举区间起点
```
## 题目
[486. 预测赢家](https://leetcode.cn/problems/predict-the-winner/)
# 取后有影响
因为取后有影响，因此区间的起点和终点并非i和j，而是第三层循环的枚举点
```java
     for(i)//枚举区间长度
         for(j=i-1) //枚举区间起点  
           for(k=j-1)// 枚举区间中的点
```

## 题目

[312. 戳气球](https://leetcode.cn/problems/burst-balloons/)
