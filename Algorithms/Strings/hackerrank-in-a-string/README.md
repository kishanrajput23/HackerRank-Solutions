## [HackerRank in a String!](https://www.hackerrank.com/challenges/hackerrank-in-a-string/problem)

**Domain:** Algorithms  
**Subdomain:** Strings  
**Difficulty:** Easy

**Problem Description:**

We say that a string contains the word `hackerrank` if a [subsequence](https://en.wikipedia.org/wiki/Subsequence) of its characters spell the word `hackerrank`.  Remeber that a subsequence maintains the order of characters selected from a sequence.   

More formally, let $p[0], p[1], \cdots, p[9]$ be the respective indices of `h`, `a`, `c`, `k`, `e`, `r`, `r`, `a`, `n`, `k` in string $s$. If $p[0] < p[1] < p[2] < \cdots < p[9]$ is true, then $s$ contains `hackerrank`.

For each query, print `YES` on a new line if the string contains `hackerrank`, otherwise, print `NO`.  

**Example**  
$s=\text{haacckkerrannkk}$  

This contains a subsequence of all of the characters in the proper order.  Answer `YES`  

$s=\text{haacckkerannk}$  

This is missing the second 'r'.  Answer `NO`.  

$s = \text{hccaakkerrannkk}$  

There is no 'c' after the first occurrence of an 'a', so answer `NO`.  


**Function Description**  

Complete the *hackerrankInString* function in the editor below.   

hackerrankInString has the following parameter(s):  

- *string s:* a string   

**Returns**  

- *string:* `YES` or `NO`

**Input Format:**

The first line contains an integer $q$, the number of queries.	
Each of the next $q$ lines contains a single query string $s$.

**Constraints:**

+ $2 \le q \le 10^2$  
+ $10 \le \text{ length of }s \le 10^4$

**Sample Input 0:**

```
2
hereiamstackerrank
hackerworld
```

**Sample Output 0:**

```
YES
NO
```

**Sample Input 1:**

```
2
hhaacckkekraraannk
rhbaasdndfsdskgbfefdbrsdfhuyatrjtcrtyytktjjt
```

**Sample Output 1:**

```
YES
NO
```
