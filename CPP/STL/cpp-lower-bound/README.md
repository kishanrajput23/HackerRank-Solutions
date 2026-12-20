## [Lower Bound-STL](https://www.hackerrank.com/challenges/cpp-lower-bound/problem)

**Domain:** C++  
**Subdomain:** STL  
**Difficulty:** Easy

**Problem Description:**

You are given $N$ integers in sorted order. Also, you are given $Q$ queries. In each query, you will be given an integer and you have to tell whether that integer is present in the array. If so, you have to tell at which index it is present and if it is not present, you have to tell the index at which the smallest integer that is just greater than the given number is present.

Lower bound is a function that can be used with a sorted vector. Learn how to use lower bound to solve this problem by [clicking here](http://www.cplusplus.com/reference/algorithm/lower_bound/).

**Input Format:**

The first line of the input contains the number of integers $N$. The next line contains $N$ integers in sorted order. The next line contains $Q$, the number of queries. Then $Q$ lines follow each containing a single integer $Y$.<br>

Note: If the same number is present multiple times, you have to print the first index at which it occurs. Also, the input is such that you always have an answer for each query.

**Constraints:**

- $1 \le N \le 10^5$<br>
- $1 \le X_i \le 10^9$,where $X_i$ is $i^{th}$ element in the array.<br>
- $1 \le Q \le 10^5$<br>
- $1 \le Y \le 10^9$<br>

**Output Format:**

For each query you have to print "Yes" (without the quotes) if the number is present and at which index(1-based) it is present separated by a space.<br>

If the number is not present you have to print "No" (without the quotes) followed by the index of the next smallest number just greater than that number.<br>

You have to output each query in a new line.<br>

**Sample Input:**

```
 8
 1 1 2 2 6 9 9 15
 4
 1
 4
 9
 15
```

**Sample Output:**

```
 Yes 1
 No 5
 Yes 6
 Yes 8
```
