# 分析

状压的n的范围是（1,20),本质上就是对子集的划分和子集的枚举

for(int j = i ; j > 0 ;j = (j-1)&i ) 表示枚举i的子集

for(int j = i ; j > 0; j-=(j&-j) 表示遍历j上为1的个数


## 题目

[1255. 得分最高的单词集合](https://leetcode.cn/problems/maximum-score-words-formed-by-letters/)

[1601. 最多可达成的换楼请求数目](https://leetcode.cn/problems/maximum-number-of-achievable-transfer-requests/)

[1799. N 次操作后的最大分数和](https://leetcode.cn/problems/maximize-score-after-n-operations/)

[1986. 完成任务的最少工作时间段](https://leetcode.cn/problems/minimum-number-of-work-sessions-to-finish-the-tasks/)
