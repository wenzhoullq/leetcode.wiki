## 存在性

## 模板
比较经典的模板，值得注意的是从i=len到i=1之间的遍历
```java
        boolean[][] dp=new boolean[len+1][len+1];
        for(int i=len;i>=1;i--){
            for(int j=i;j<=len;j++){
                if(j==i||j-i>=2&&dp[i+1][j-1]&&s.charAt(i-1)==s.charAt(j-1)||j-i==1&&s.charAt(i-1)==s.charAt(j-1)) dp[i][j]=true;  
            }
        }
```

## 题目
