## [Pangrams](https://www.hackerrank.com/challenges/pangrams/problem)

**Domain:** Algorithms  
**Subdomain:** Strings  
**Difficulty:** Easy

**Problem Description:**

A *pangram* is a string that contains every letter of the alphabet.  Given a sentence determine whether it is a pangram in the English alphabet.  Ignore case.  Return either `pangram` or `not pangram` as appropriate.

**Example**  
$s = \text{'The quick brown fox jumps over the lazy dog'}$  

The string contains all letters in the English alphabet, so return `pangram`.

**Function Description**

Complete the function *pangrams* in the editor below.  It should return the string `pangram` if the input string is a pangram.  Otherwise, it should return `not pangram`.  

pangrams has the following parameter(s):

- *string s:* a string to test  

**Returns**  

- *string:* either `pangram` or `not pangram`

**Input Format:**

A single line with string $s$.

**Constraints:**

$0 \lt \text{ length of } s  \le 10^3$  
Each character of $s$, $s[i] \in \{a-z, A-Z, \textit{space}\}$

**Sample Input:**

<p><strong>Sample Input 0</strong>  </p>

<p><code>We promptly judged antique ivory buckles for the next prize</code></p>

<p><strong>Sample Output 0</strong></p>

<p><code>pangram</code></p>

<p><strong>Sample Explanation 0</strong></p>

<p>All of the letters of the alphabet are present in the string.  </p>

<p><strong>Sample Input 1</strong>  </p>

<p><code>We promptly judged antique ivory buckles for the prize</code></p>

<p><strong>Sample Output 1</strong></p>

<p><code>not pangram</code></p>

<p><strong>Sample Explanation 0</strong></p>

<p>The string lacks an <code>x</code>.  </p>
