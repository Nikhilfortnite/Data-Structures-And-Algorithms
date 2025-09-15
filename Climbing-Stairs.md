# 🧗‍♂️ Climbing Stairs - LeetCode Problem

**Link:** [Climbing Stairs](https://leetcode.com/problems/climbing-stairs/description/)  

---

## Problem Statement
You are climbing a staircase. It takes **n** steps to reach the top.  

Each time, you can climb either:
- **1 step**, or  
- **2 steps**  

Return the number of **distinct ways** to reach the top.

---

## Java Solution
Memoization
```
class Solution {
    public int climbStairs(int n) {
        if(n==0) return 0;
        if(n==1) return 1;
        int[] dp = new int[n];
        for(int i=0; i<n; i++){
            dp[i] = -1;
        }
        return helper(n, dp);
    }

    static int helper(int remaining, int[] dp){
        if(remaining<0) return 0;
        if(remaining==0) return 1;
        if(dp[remaining-1]!=-1) return dp[remaining-1];
        return dp[remaining-1] = helper(remaining-1, dp) + helper(remaining-2, dp);
    }

}

```

Tabulation

```java
class Solution {
    public int climbStairs(int n) {
        if (n == 0) return 0;
        if (n == 1) return 1;

        int[] dp = new int[n + 1];
        dp[1] = 1;
        dp[2] = 2;

        for (int i = 3; i <= n; i++) {
            dp[i] = dp[i - 1] + dp[i - 2];
        }

        return dp[n];
    }
}