# LeetCode 1796 - Second Largest Digit in a String

[Problem](https://leetcode.com/problems/second-largest-digit-in-a-string/)

Scan the string once. Keep the two largest distinct digits seen so far, using `-1` for each missing value. When a new maximum arrives, save the old maximum in `second` before replacing `first`. Otherwise, update `second` only if the digit is strictly between the two values.

**Time:** O(n) for n characters. **Extra space:** O(1).

---

## Java

```java
class Solution {
    public int secondHighest(String s) {
        int first = -1,
            second = -1;
        for (int i = 0; i < s.length(); i++) {
            char c = s.charAt(i);
            if (Character.isDigit(c)) {
                int num = c - '0';
                if (num > first) {
                    second = first;
                    first = num;
                } else if (num < first && num > second) {
                    second = num;
                }
            }
        }
        return second;
    }
}
```

---

## Python

```python
class Solution:
    def secondHighest(self, s: str) -> int:
        first = second = -1
        for c in s:
            if '0' <= c <= '9':
                num = int(c)
                if num > first:
                    second, first = first, num
                elif second < num < first:
                    second = num
        return second
```

---

## C++

```cpp
#include <string>

class Solution {
public:
    int secondHighest(const std::string& s) {
        int first = -1, second = -1;
        for (char c : s) {
            if (c < '0' || c > '9') continue;
            int num = c - '0';
            if (num > first) {
                second = first;
                first = num;
            } else if (num < first && num > second) {
                second = num;
            }
        }
        return second;
    }
};
```

---

## C

```c
int secondHighest(char *s) {
    int first = -1, second = -1;
    for (; *s; ++s) {
        if (*s < '0' || *s > '9') continue;
        int num = *s - '0';
        if (num > first) {
            second = first;
            first = num;
        } else if (num < first && num > second) {
            second = num;
        }
    }
    return second;
}
```
