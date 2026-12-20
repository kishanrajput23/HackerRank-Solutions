## [Mars Exploration](https://www.hackerrank.com/challenges/mars-exploration/problem)

**Domain:** Algorithms  
**Subdomain:** Strings  
**Difficulty:** Easy

**Problem Description:**

A space explorer's ship crashed on Mars! They send a series of `SOS` messages to Earth for help. 

<img src="https://s3.amazonaws.com/hr-challenge-images/16032/1453204202-9e3fd295bb-NASA_Mars_Rover.jpg" title="NASA_Mars_Rover.jpg" />

Letters in some of the `SOS` messages are altered by cosmic radiation during transmission. Given the signal received by Earth as a string, $s$, determine how many letters of the `SOS` message have been changed by radiation.

**Example**  

$s = \text{'SOSTOT'}$  

The original message was `SOSSOS`.  Two of the message's characters were changed in transit.  

**Function Description**

Complete the *marsExploration* function in the editor below.  

marsExploration has the following parameter(s):

- *string s:* the string as received on Earth  

**Returns**  

- *int:* the number of letters changed during transmission

**Input Format:**

There is one line of input: a single string, $s$.

**Constraints:**

* $1 \le \text{ length of }s \le 99$
* $ \text{ length of }s \text{ modulo } \ 3=0$
* $s$ will contain only uppercase English letters, ascii[A-Z].

**Sample Input 0:**

```
SOSSPSSQSSOR
```

**Sample Output 0:**

```
3
```

**Sample Input 1:**

```
SOSSOT
```

**Sample Output 1:**

```
1
```

**Sample Input 2:**

```
SOSSOSSOS
```

**Sample Output 2:**

```
0
```

**Explanation 2:**

<p>Since no character is altered, return 0.</p>
