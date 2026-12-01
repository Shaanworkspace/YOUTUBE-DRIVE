# LeetCode 1201 - Ugly Number III

**Problem Link:** https://leetcode.com/problems/ugly-number-iii/

**Companies:** American Express

**Approach:** Binary Search + Inclusion-Exclusion Principle

The count of ugly numbers ≤ x is monotonic. Binary search on [1, 2×10⁹] to find the smallest x where count ≥ n. The count uses inclusion-exclusion: add multiples of a, b, c; subtract pairwise LCM overlaps (a,b), (b,c), (a,c); add back triple LCM (a,b,c). LCM formula: lcm(a,b) = a / gcd(a,b) * b (division first prevents overflow).

**Complexity:** Time O(log 2e9) ≈ 31 iterations | Space O(1)

---

## Java

```java
class Solution {

    public int nthUglyNumber(int n, int a, int b, int c) {

        long ab = lcm(a, b);
        long bc = lcm(b, c);
        long ac = lcm(a, c);

        long abc = lcm(ab, c);

        long low = 1;
        long high = 2_000_000_000L;

        while (low < high) {

            long mid = low + (high - low) / 2;

            long count = mid / a
                       + mid / b
                       + mid / c
                       - mid / ab
                       - mid / bc
                       - mid / ac
                       + mid / abc;

            if (count >= n) {
                high = mid;
            }
            else {
                low = mid + 1;
            }
        }

        return (int) low;
    }

    // Calculate GCD
    private long gcd(long a, long b) {

        if (b == 0) {
            return a;
        }

        return gcd(b, a % b);
    }

    // Calculate LCM
    private long lcm(long a, long b) {

        return (a / gcd(a, b)) * b;
    }
}
```

---

## Python

```python
from math import gcd

class Solution:
    def nthUglyNumber(self, n: int, a: int, b: int, c: int) -> int:
        def lcm(x: int, y: int) -> int:
            return x // gcd(x, y) * y

        ab = lcm(a, b)
        bc = lcm(b, c)
        ac = lcm(a, c)
        abc = lcm(ab, c)

        low, high = 1, 2_000_000_000

        while low < high:
            mid = low + (high - low) // 2
            count = (
                mid // a
                + mid // b
                + mid // c
                - mid // ab
                - mid // bc
                - mid // ac
                + mid // abc
            )
            if count >= n:
                high = mid
            else:
                low = mid + 1

        return low
```

---

## C++

```cpp
class Solution {
public:
    int nthUglyNumber(int n, int a, int b, int c) {
        long ab = lcm(a, b);
        long bc = lcm(b, c);
        long ac = lcm(a, c);
        long abc = lcm(ab, c);

        long low = 1;
        long high = 2000000000L;

        while (low < high) {
            long mid = low + (high - low) / 2;
            long count = mid / a
                       + mid / b
                       + mid / c
                       - mid / ab
                       - mid / bc
                       - mid / ac
                       + mid / abc;

            if (count >= n) {
                high = mid;
            } else {
                low = mid + 1;
            }
        }

        return static_cast<int>(low);
    }

private:
    long gcd(long a, long b) {
        return b == 0 ? a : gcd(b, a % b);
    }

    long lcm(long a, long b) {
        return (a / gcd(a, b)) * b;
    }
};
```

---

## C

```c
int nthUglyNumber(int n, int a, int b, int c) {
    long ab = lcm(a, b);
    long bc = lcm(b, c);
    long ac = lcm(a, c);
    long abc = lcm(ab, c);

    long low = 1;
    long high = 2000000000L;

    while (low < high) {
        long mid = low + (high - low) / 2;
        long count = mid / a
                   + mid / b
                   + mid / c
                   - mid / ab
                   - mid / bc
                   - mid / ac
                   + mid / abc;

        if (count >= n) {
            high = mid;
        } else {
            low = mid + 1;
        }
    }

    return (int)low;
}

long gcd(long a, long b) {
    return b == 0 ? a : gcd(b, a % b);
}

long lcm(long a, long b) {
    return (a / gcd(a, b)) * b;
}
```