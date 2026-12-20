## [Game of Thrones - I](https://www.hackerrank.com/challenges/game-of-thrones/problem)

**Domain:** Algorithms  
**Subdomain:** Strings  
**Difficulty:** Easy

**Problem Description:**

Dothraki are planning an attack to usurp King Robert's throne. King Robert learns of this conspiracy from Raven and plans to lock the single door through which the enemy can enter his kingdom.

![door](https://s3.amazonaws.com/hr-assets/0/1526565753-0c557c119f-game-of-thrones.png "block")

But, to lock the door he needs a key that is an [anagram](https://en.wikipedia.org/wiki/Anagram) of a [palindrome](http://en.wikipedia.org/wiki/Palindrome).  He starts to go through his box of strings, checking to see if they can be rearranged into a palindrome.  Given a string, determine if it can be rearranged into a palindrome.  Return the string `YES` or `NO`.  

**Example**   
$s = \text{'aabbccdd'}$  

One way this can be arranged into a palindrome is $abcddcba$.  Return `YES`.

**Function Description**  
Complete the *gameOfThrones* function below. 

gameOfThrones has the following parameter(s):  

- *string s*: a string to analyze   

**Returns**  

- *string:*  either `YES` or `NO`

**Input Format:**

A single line which contains $s$.

**Constraints:**

+ $1 \le$ |s| $\le 10^5$  
+ $s$ contains only lowercase letters in the range $ascii[a\ldots z]$

**Sample Input 0:**

```
aaabbbb
```

**Sample Output 0:**

```
YES
```

**Explanation 0:**

<p>A palindromic permutation of the given string is <em>bbaaabb</em>.   </p>

**Sample Input 1:**

```
cdefghmnopqrstuvw
```

**Sample Output 1:**

```
NO
```

**Explanation 1:**

<p>Palindromes longer than 1 character are made up of <em>pairs</em> of characters.  There are none here.  </p>

**Sample Input 2:**

```
cdcdcdcdeeeef
```

**Sample Output 2:**

```
YES
```

**Explanation 2:**

<p>An example palindrome from the string:  <em>ddcceefeeccdd</em>.</p>
