## [Birthday Cake Candles](https://www.hackerrank.com/challenges/birthday-cake-candles/problem)

**Domain:** Algorithms  
**Subdomain:** Warmup  
**Difficulty:** Easy

**Problem Description:**

You are in charge of the cake for a child's birthday. It will have one candle for each year of their total age. They will only be able to blow out the tallest of the candles. Your task is to count how many candles are the tallest.

**Example**  

$candles = [4, 4, 1, 3]$

The tallest candles are `4` units high. There are `2` candles with this height, so the function should return `2`.

**Function Description**

Complete the function $birthdayCakeCandles$ with the following parameter(s):

- $int\ candles[n]$: the candle heights     

**Returns**  

- $int$: the number of candles that are tallest

**Input Format:**

The first line contains a single integer, $n$, the size of $candles[]$.  	
The second line contains $n$ space-separated integers, where each integer $i$ describes the height of $candles[i]$.

**Constraints:**

- $1 \le n \le 10^{5}$  
- $1 \le candles[i] \le 10^{7}$

**Sample Input 0:**

```
4
3 2 1 3
```

**Sample Output 0:**

```
2
```
