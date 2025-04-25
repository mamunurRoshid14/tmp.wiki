### Problem 2: Car Race

**Problem Statement: Overtaking Time**

Two cars, A and B, are driving in the same direction along a straight road. At a certain time, Car A is at position \( $x_a$ \) meters with a constant speed of \( $v_a$ \) meters per second (m/s), and Car B is at position \( $x_b4$ \) meters with a constant speed of \( $v_b$ \) m/s, where \( $x_a \leq x_b$ \). You need to determine the smallest non-negative integer time \( $t$ \) (in seconds) after which Car A overtakes Car B.

**Input Constraints:**
- \( $1 \leq T \leq 10^4$ \), the number of test cases.
- For each test case:
  - \( $0 \leq x_a \leq x_b \leq 10^5$ \), the initial positions in meters.
  - \( $0 \leq v_a, v_b \leq 10^5$ \), the speeds in m/s.

**Task:**
For each test case, compute the smallest non-negative integer \( $t$ \) (in seconds) such that Car A's position is at least equal to Car B's position at time \( $t$ \). If no such integer time exists or overtaking is not possible output \(-1\).

**Input Format:**
- The first line contains an integer \( $T$ \), the number of test cases.
- For each test case:
  - A single line containing four integers: \( $x_a$ \), \( $x_b$ \), \( $v_a$ \), \( $v_b$ \), representing the initial position of Car A, the initial position of Car B, the speed of Car A, and the speed of Car B, respectively.

**Output Format:**
- For each test case, output a single integer \( $t$ \) on a new line, the smallest non-negative integer time (in seconds) when Car A's position is equal to or greater than Car B's position. If overtaking is not possible or no such integer time exists, output \(-1\).

**Example:**
**Input:**
```
3
0 5 2 1
0 5 1 2
5 5 3 2
```
**Output:**
```
5
-1
0
```

**Explanation:**
- **Test Case 1:**
  - \( $x_a = 0$ \), \( $x_b = 5$ \), \( $v_a = 2$ \), \( $v_b = 1$ \).
  - At \( $t = 5$ \):
    - Position of A: \( $0 + 2 \cdot 5 = 10$ \) meters.
    - Position of B: \( $5 + 1 \cdot 5 = 10$ \) meters.
  - Output: \( 5 \) (positions equal at \( t = 5 \)).
- **Test Case 2:**
  - \( $x_a = 0$ \), \( $x_b = 5$ \), \( $v_a = 1$ \), \( $v_b = 2$ \).
  - Car A is behind (\( $x_a < x_b$ \)) and slower (\( $v_a < v_b$ \)), so overtaking is impossible.
  - Output: \(-1\).
- **Test Case 3:**
  - \( $x_a = 5$ \), \( $x_b = 5$ \), \( $v_a = 3$ \), \( $v_b = 2$ \).
  - At \( $t = 0$ \):
    - Position of A: \( $5 + 3 \cdot 0 = 5$ \) meters.
    - Position of B: \( $5 + 2 \cdot 0 = 5$ \) meters.
  - Since \( $x_a = x_b$ \), Car A is already at the same position as Car B at \( $t = 0$ \), and \( $v_a > v_b$ \), so overtaking occurs at \( $t = 0$ \).
  - Output: \( 0 \).
