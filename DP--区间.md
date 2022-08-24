# 闭区间
 
像合并类的，采用的是闭区间，代价是前缀和

## 

[石子合并](http://oj.daimayuan.top/course/5/problem/199)

[201. 石子合并2](http://oj.daimayuan.top/problem/201) 破环成链，且最大值在长度为[0,len-1]上取

[合并金币](https://www.nowcoder.com/questionTerminal/6d3ccbc5b6ad4f12b8fe4c97eaf969e0)

[P1880 [NOI1995] 石子合并](https://www.luogu.com.cn/problem/P1880) 破环成链

[P3146 [USACO16OPEN] 2048](https://www.luogu.com.cn/problem/P3146)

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

* 区间博弈    

dp代表（i,j）内先手，用num[i]-dp代表自己手里的数目

[486. 预测赢家](https://leetcode.cn/problems/predict-the-winner/)

[877. 石子游戏](https://leetcode.cn/problems/stone-game/)
# 取后有影响
因为取后有影响，因此区间的起点和终点并非i和j，而是第三层循环的枚举点
```java
     for(i)//枚举区间长度
         for(j=i-1) //枚举区间起点  
           for(k=j-1)// 枚举区间中的点
```

## 题目

[312. 戳气球](https://leetcode.cn/problems/burst-balloons/)
