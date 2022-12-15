# 分析

状压的n的范围是（1,20),本质上就是对子集的划分和子集的枚举

j&-j 取最低位的1

（(j>>1)&k)!=0||((k>>1)&j)!=0 j和k二进制是否有相邻的1

for(int j = i ; j > 0 ;j = (j-1)&i ) 表示枚举i的子集

for(int j = i ; j > 0; j-=(j&-j) 表示遍历j上为1的个数


## 题目


[1255. 得分最高的单词集合](https://leetcode.cn/problems/maximum-score-words-formed-by-letters/)

[1601. 最多可达成的换楼请求数目](https://leetcode.cn/problems/maximum-number-of-achievable-transfer-requests/)

[1986. 完成任务的最少工作时间段](https://leetcode.cn/problems/minimum-number-of-work-sessions-to-finish-the-tasks/)

* 多层状压

[1349. 参加考试的最大学生数](https://leetcode.cn/problems/maximum-students-taking-exam/description/)

* 状压双选

```java
 int len = nums.length, n = 1<<len;
        int[] dp = new int[n];
        for(int i = 0 ; i < n ; i++){
            int k = Integer.bitCount(i);
            if(k%2!=0) continue;
            for(int j = 0 ; j < len-1;j++){
                if(((i>>j)&1)==0) continue;//没有被选择的去除
                for(int l = j + 1; l < len ;l++){
                    if(((i>>l)&1)==0) continue;//没有被选择的去除
                    dp[i] = Math.max(dp[i],dp[i^(1<<j)^(1<<l)] + );//去除被选择的
                }
            }
        }
        return dp[n-1];

```
[1799. N 次操作后的最大分数和](https://leetcode.cn/problems/maximize-score-after-n-operations/)

[1947. 最大兼容性评分和](https://leetcode.cn/problems/maximum-compatibility-score-sum/)（二分图,转换为状压）

* 状压多选

```java 如果用for循环,因为不知道一次选几个,因此得换个方式,j是枚举i的子集,然后注意j和i的个数；
dp[]的时候初始化上从1开始,因为无法选择j==0的

```
[1681. 最小不兼容性](https://leetcode.cn/problems/minimum-incompatibility/)(通过枚举子集

* 状压拆分

一般状压是n=15,如果遇到n=30,分成两部分进行状压,第一部分用map存储

[805. 数组的均值分割](https://leetcode.cn/problems/split-array-with-same-average/)
