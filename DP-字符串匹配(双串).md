## 模板
```java
     int len1=s.length(),len2=p.length();
        [][] dp=new [len1+1][len2+1]; //dp的类型就是返回的类型
        dp[0][0]=;//dp[0][0]初始化
        for(int i=1;i<=len2;i++)//注意dp[0][i]的匹配，因为在下面的两层for循环中是不会涉及到dp[0][i]的赋值
        for(int i=1;i<=len1;i++){
            char c1=s.charAt(i-1);
            for(int j=1;j<=len2;j++){
               char c2=p.charAt(j-1);
              if(C1==c2) //如果相同
              else 如果不同
            }
        }
        return dp[len1][len2];
```
## 题目

[10. 正则表达式匹配](https://leetcode.cn/problems/regular-expression-matching/) else if(c2=='*') 

[44. 通配符匹配](https://leetcode.cn/problems/wildcard-matching/)

[72. 编辑距离](https://leetcode.cn/problems/edit-distance/)

[97. 交错字符串](https://leetcode.cn/problems/interleaving-string/)

[115. 不同的子序列](https://leetcode.cn/problems/distinct-subsequences/) 这里的dp[i][j]的意思是`前i个和前j个`字符串匹配能匹配几个，如果匹配上了，那么就是选择要和不要，如果匹配不上，那么则只能选择不上
