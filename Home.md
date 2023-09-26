## TreeSet

因为TreeSet的比较函数,TreeSet<Integer> ts = new TreeSet<>((a,b)->nums[a]!=nums[b]),即便是a!=b,在ts.add(a)和ts.add(b)中,a和b会被去重,因此如果想写,则需要改为TreeSet<Integer> ts = new TreeSet<>((a,b)->nums[a]!=nums[b]?nums[a]-nums[b]:a-b)

## TreeMap 

```java
//合并
 tm.merge(num,1,Integer::sum); //替代tm.put(num,tm.getOrDefault(num,0)+1);

//按value降序
       for(var e:tm.descendingMap().entrySet()){
          int c = e.getKey(), num = e.getValue();
       }
```

## 仅由字母构成的字符串

仅由字母构成的字符串通常涉及到枚举，即一个int[] cnt = new int[26]的数组,然后枚举a-z字母

## 快读快写

```java

import java.util.*;
import java.io.*;
public class Main {
    public static void main(String[] args) throws IOException{
        BufferedReader in = new BufferedReader(new InputStreamReader(System.in));
        PrintWriter pw = new PrintWriter(new BufferedWriter(new OutputStreamWriter(System.out)));
        pw.println();
        pw.close();//有close才有最后的输出
    }
}

```

## 回文

修改一个字符串的回文,是看他不一样的地方的数量和修改的次数之间的比较,k>=cnt/2,如abc，这里的cnt是3，只需要修改一次即可

## 数组映射

写一个map[]函数 ，初始化0-i,然后对map函数排序，它对应的值就是原数组的下标

## DP

DP的难点在于状态的设计，**一般给了什么条件，就要从这里选择给的条件设计状态**，一般是次数,物品的种类为第一维度,第二维度一般是题目给予的条件之一，dp[次数][长度] = ,然后枚举最后一个字符

DP题有刷表和填表，刷表就是从现在已知的状态推未来的状态，填表则是从之前的状态推现在的状态，**一般来说都是填表法居多**

除了老生常谈的地推方程，还有个很重要的是区间的缩小。

将问题规模减小的方式有很多种，一些典型的减小方式是动态规划分类的依据，例如线性，区间，树形等。这里考虑数组上常用的两种思路：

* 每次将问题规模减少一半

* 每次减少一个


## 最少

最少关键词，往往有如下思路

* 二分

二分的解法往往需要check函数和别的算法结合

* 贪心/dp

最少常常和贪心挂钩，**即便是没有用贪心的重排也隐藏着贪心的思想**

为什么贪心和dp放一起，因为贪心和dp的情况比较像：贪心只考虑当前最优解，别的就不管了，为了维护贪心成立，往往都需要Arrays.sort()进行重排；而dp则是从**dp[i-1]**的情况**枚举**过来，所以一定能推出最少；那如何考虑贪心和dp呢？除非一眼看出这题是dp的经典题型，可以先考虑贪心，**如果发现贪心的枚举情况太多了**，则考虑dp

* bfs

为什么有bfs没有dfs?因为bfs是第一个满足后，直接就返回答案，而dfs需要枚举的情况大于bfs,因此dfs可解的bfs往往都可以解，而bfs不可解的dfs也不可解。但是bfs也经常超时，所以bfs解**最少**的选择并不多





## 前缀和/差分/树状数组/线段树

数组不变，区间查询：前缀和

数组单点修改，区间查询：树状数组

数组区间修改，单点查询：差分

数组区间修改，区间查询：线段树

## 整型溢出

在计算过程中可能会出现整型溢出，如二分算法的`(left+right)/2`,因此可以使用`left+（right-left)/2`;在大量的int求和计算中，也会出现整型溢出，因此需要long中间替代，然后
结果返回（int）(ans)，值得注意的是**第二个括号不能省略**，因为可能会出现`(int)(ans%mod)`的计算需求，忽略了就会报错。顺便一提的是科学计数法中，1e9+7是double值，因此需要强制转化`int mod=(int) (1e9+1)`

## 拆包问题

在HashMap<Integer,Integer>中，**get后得到的是Integer,**放到sort里比较可能是比较地址，因此需要加(int)进行拆包

## 时间复杂度

| 数据规模 | 算法可接受时间复杂度 | 常见题型              |
| -------- | :------------------- | --------------------- |
| <= 10    | O(n!)                | 全排列回溯            |
| <= 30    | O(2^n)               | dfs                   |
| <= 100   | O(n^4)               | 四层for循环无优化     |
| <= 500   | O(n^3)               | 三层for循环无优化     |
| < 10^4  | O(n^2)               | 二层for循环无优化     |
| <= 10^6  | O(nlogn)             | 快排，归并，二分*O(n)|
| <= 10^7  | O(n)                 | 遍历                  |
| <= 10^14 | O(sqrt(n))           |                       |
| -        | O(logn)              | 二分                  |

## 数学

```java
    //快速幂
    private long pow(long x, int n) {
        long res = 1;
        for (; n > 0; n /= 2) {
            if (n % 2 > 0)
                res = res * x % MOD;
            x = x * x % MOD;
        }
        return res;
    }

    // 组合数
    private long comb(long n, int k) {
        long res = n;
        for (int i = 2; i <= k; i++)
            res = res * --n / i; 
        return res % MOD;
    }

```

## ArrayListVSLinkedList

容知ArrayLit底层是数组，而LinkedList底层是链表，如果涉及到get操作，那么选择ArrayList；因为数据较小的时候相差不大，但是数据较大的时候get方法的O(n)和O(1)就体现出来了

## 子序列

看见子序列，首先要弄清楚子序列的定义：到底是连续的子序列，还是非连续的子序列

* 连续子序列 

滑动窗口/前缀和

* 非连续子序列

1.  如果求具体排序，则是dfs模板；
2.  如果是求长度，则可以arrays.sort()后求滑动窗口；
3.  如果是最长上升子序列/最长公共子序列等，则是dp,**它的精髓在于以这个字符结尾的子序列取和不取**](https://mojie.nl/api/v1/client/subscribe?token=7ad7f17e3333a029d5806e0b35377478)](https://mojie.nl/api/v1/client/subscribe?token=7ad7f17e3333a029d5806e0b35377478)