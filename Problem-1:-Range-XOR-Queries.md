### Problem 1: Range XOR Queries

**Problem Statement:**

You are given an array \( A \) of \( N \) integers. You need to process \( Q \) queries, where each query provides two integers \( L \) and \( R \) (1-based indexing) such that \( $1 \leq L \leq R \leq N $\). For each query, compute the bitwise XOR of all elements in the subarray \( $A[L \dots R]$ \). The problem consists of multiple test cases.

**Input Constraints:**
- \( $1 \leq T \leq 10^4$ \), the number of test cases.
- For each test case:
  - \( $1 \leq N \leq 2 \times 10^5$ \), the size of the array.
  - \( $1 \leq Q \leq 2 \times 10^5$ \), the number of queries.
  - \( $1 \leq L \leq R \leq N $\).
  - \( $0 \leq A[i] \leq 10^9$ \), the elements of the array are non-negative integers.
- The sum of \( N \) across all test cases does not exceed \( $2 \times 10^5$ \).
- The sum of \( Q \) across all test cases does not exceed \( $2 \times 10^5$ \).

**Task:**
For each query \( (L, R) \) in each test case, output the bitwise XOR of the elements \( $A[L] \oplus A[L+1] \oplus \dots \oplus A[R]$ \).

**Input Format:**
- The first line contains an integer \( T \), the number of test cases.
- For each test case:
  - The first line contains two integers \( N \) and \( Q \), the size of the array and the number of queries.
  - The second line contains \( N \) integers \( A[1], A[2], \dots, A[N] \), representing the array.
  - The next \( Q \) lines each contain two integers \( L \) and \( R \), representing a query.

**Output Format:**
- For each query in each test case, output a single integer on a new line, representing the bitwise XOR of the elements in the range \( [L, R] \).

**Example:**

**Input:**
```
2
5 3
1 2 3 4 5
1 3
2 4
1 5
3 2
1 2 3
1 2
2 3
```
**Output:**
```
0
5
1
3
1
```

**Explanation:**
- **Test Case 1:**
  - Query \( $(1, 3) \): \( 1 \oplus 2 \oplus 3 = 0$ \)
  - Query \( $(2, 4) \): \( 2 \oplus 3 \oplus 4 = 5$ \)
  - Query \( $(1, 5) \): \( 1 \oplus 2 \oplus 3 \oplus 4 \oplus 5 = 1$ \)
- **Test Case 2:**
  - Query \( $(1, 2) \): \( 1 \oplus 2 = 3$ \)
  - Query \( $(2, 3) \): \( 2 \oplus 3 = 1$ \)

---

**Validation Code:**
```
#include <bits/stdc++.h>
using namespace std;

int32_t main() {
    ios::sync_with_stdio(false);
    cin.tie(0);
    int t=1;
    cin >> t;
    for(int it=1; it<=t; it++) {
        int n,q; cin>>n>>q;
        long long arr[n+2]; for(int i=1;i<=n;i++)cin>>arr[i];
        arr[0]=0; for(int i=1;i<=n;i++)arr[i]^=arr[i-1];
        while(q--){
            int l,r; cin>>l>>r;
            cout<<(arr[r]^arr[l-1])<<"\n";
        }
    }
    return 0;
}
```