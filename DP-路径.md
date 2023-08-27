路径DP一定要先初始化,即对dp赋值-1,然后递推路径的时候需要上一层不为-1,易错点

## 右下行走路径

## 分析
关键词是右下/左上行走(如果是四个方向行走的话则是dfs了)，并且起点是(0,0)或则(y,x)；

## 题目


[62. 不同路径](https://leetcode.cn/problems/unique-paths/)

[63. 不同路径 II](https://leetcode.cn/problems/unique-paths-ii/)

[64. 最小路径和](https://leetcode.cn/problems/minimum-path-sum/submissions/)

[174. 地下城游戏](https://leetcode.cn/problems/dungeon-game/)这个存在着资源消耗，但是从右下往左上走的话就可以降维了

[1301. 最大得分的路径数目](https://leetcode.cn/problems/number-of-paths-with-max-score/) 其实这是道简单题，不存在着资源消耗的说法，每次更新dp的时候更新f即可

[6203. 矩阵中和能被 K 整除的路径](https://leetcode.cn/problems/paths-in-matrix-whose-sum-is-divisible-by-k/)

[1463. 摘樱桃 II](https://leetcode.cn/problems/cherry-pickup-ii/) 主要在于初始化，易漏

[1594. 矩阵的最大非负积](https://leetcode.cn/problems/maximum-non-negative-product-in-a-matrix/)(老老实实按照原版初始化好了)

## 向下行走路径

## 分析

关键词是向下行走

[118. 杨辉三角](https://leetcode.cn/problems/pascals-triangle/)

[119. 杨辉三角 II](https://leetcode.cn/problems/pascals-triangle-ii/submissions/)

[120. 三角形最小路径和](https://leetcode.cn/problems/triangle/)

[1289. 下降路径最小和  II](https://leetcode.cn/problems/minimum-falling-path-sum-ii/)

## 记忆化dfs/资源消耗型

## 分析

指的是既可以用记忆化dfs又可以用dp的题,其中分为资源消耗型，资源消耗可以是显性已经告知的资源，也可能是运行中形成的约束

## 题目

[576. 出界的路径数](https://leetcode.cn/problems/out-of-boundary-paths/)

[1575. 统计所有可行路径](https://leetcode.cn/problems/count-all-possible-routes/)

[2267. 检查是否有合法括号字符串路径](https://leetcode.cn/problems/check-if-there-is-a-valid-parentheses-string-path/)