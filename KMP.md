## 分析

[kmp](https://oi-wiki.org/string/kmp/)

next数组种，j=next[i-1]代表的是**前缀函数和后缀函数**已经**匹配上的长度**了，而每次i的滑动，仅仅只需要比较 str[j]和str[i]是否相等，如果相等则新的匹配上的长度是j+1,如果没有匹配上的话那么j=next[j-1](因为j代表的是长度，是从0到j位置,通过next数组更新新的长度)

## 模板

## 题目

[1316. 不同的循环子字符串](https://leetcode.cn/problems/distinct-echo-substrings/)



 