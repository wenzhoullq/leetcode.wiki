# 最长上升子序列（lis）

## 模板

lis是最经典的单串问题，根据分析可知，它是依赖于dp(1)同时它还是依赖于dp[0->i-1]的,从dp[0->i-1]中寻找满足题意的dp[j]于dp[i]进行比较；
如果遇到多维度比较，则先让一个维度排列好
* 模板一
```java
   int[] dp;
   for(int i=0;i<len;i++) dp[i]=//初始化dp
   for(int i=0;i<len;i++){
       for(int j=0;j<i;j++){
           if(j满足题意)
             dp[i]=Math.max(dp[j]+,dp[i]);
             ans=Math.max(ans,dp[i]);
       }
   }

``
* 模板二 

如果时间复杂度要求在O(log n),那么出现二分模板

```java

        int[] tail=new int[nums.length];
        int length=0;
        for(int i=0;i<nums.length;i++){
            int left=0,right=length;
            while(left<right){
                int mid=(left+right)/2;
                if(tail[mid]<nums[i]) left=mid+1;
                else right=mid;
            }
            tail[left]=nums[i];
            if(right==length){
                length++;
            }
        }

```

* 题目

[300. 最长递增子序列](https://leetcode.cn/problems/longest-increasing-subsequence/)

[354. 俄罗斯套娃信封问题](https://leetcode.cn/problems/russian-doll-envelopes/)

[646. 最长数对链](https://leetcode.cn/problems/maximum-length-of-pair-chain/)

[673. 最长递增子序列的个数](https://leetcode.cn/problems/number-of-longest-increasing-subsequence/)

[674. 最长连续递增序列](https://leetcode.cn/problems/longest-continuous-increasing-subsequence/)

[960. 删列造序 III](https://leetcode.cn/problems/delete-columns-to-make-sorted-iii/)

[1048. 最长字符串链](https://leetcode.cn/problems/longest-string-chain/)

[1626. 无矛盾的最佳球队](https://leetcode.cn/problems/best-team-with-no-conflicts/)

[面试题 08.13. 堆箱子](https://leetcode.cn/problems/pile-box-lcci/)

[面试题 17.08. 马戏团人塔](https://leetcode.cn/problems/circus-tower-lcci/)


