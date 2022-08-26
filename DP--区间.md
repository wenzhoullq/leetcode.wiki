# 闭区间
 
像合并类的，采用的是闭区间，代价是前缀和

```java
   for(int i = 2 ; i <= len; i++) //枚举区间长度
      for( int j = 0; j + i -1< len ;j++) //枚举起点
             int k = j + i -1;           
          for( int l = k; l <k ;l++) //枚举分割点，值得注意的是，因为分割点在l和l+1,因此 l < k 
```

## 

[石子合并](http://oj.daimayuan.top/course/5/problem/199)

[201. 石子合并2](http://oj.daimayuan.top/problem/201) 破环成链，且最大值在长度为[0,len-1]上取

[合并金币](https://www.nowcoder.com/questionTerminal/6d3ccbc5b6ad4f12b8fe4c97eaf969e0)

[P1880 [NOI1995] 石子合并](https://www.luogu.com.cn/problem/P1880) 破环成链

[P3146 [USACO16OPEN] 2048](https://www.luogu.com.cn/problem/P3146)

#  开区间
因为取后有影响，注意取得起点
```java
     for(int i = 3 ; i<=len ;i++ )//枚举区间长度,注意取得初始长度
         for(int j = 0;j + i -1< len;j++) // 枚举区间起点  
               int k = j+ i -1;
           for(int l = j + 1;l < k ; l++)// 枚举区间中的点,注意被取的起点和终点
```

## 题目

[312. 戳气球](https://leetcode.cn/problems/burst-balloons/)

* 区间博弈    

dp代表（i,j）内先手，用num[i]-dp代表自己手里的数目

[486. 预测赢家](https://leetcode.cn/problems/predict-the-winner/)

[877. 石子游戏](https://leetcode.cn/problems/stone-game/)

