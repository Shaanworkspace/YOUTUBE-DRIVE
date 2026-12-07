# LeetCode 2086 - Minimum Number of Food Buckets to Feed the Hamsters

---

## Java

```java
class Solution {
    public int minimumBuckets(String hamsters) {
        int n = hamsters.length();

        int count = 0;
        int i = 0;
        while (i < n) {
            if (hamsters.charAt(i) == 'H') {
                if (i + 1 < n && hamsters.charAt(i + 1) == '.') {
                    count++;
                    i += 3;
                } else if (i - 1 >= 0 && hamsters.charAt(i - 1) == '.') {
                    count++;
                    i += 1;
                } else {
                    return -1;
                }
            } else {
                i++;
            }
        }

        return count;
    }
}
```

---

## Python

```python
class Solution:
    def minimumBuckets(self, hamsters: str) -> int:
        n = len(hamsters)

        count = 0
        i = 0
        while i < n:
            if hamsters[i] == 'H':
                if i + 1 < n and hamsters[i + 1] == '.':
                    count += 1
                    i += 3
                elif i - 1 >= 0 and hamsters[i - 1] == '.':
                    count += 1
                    i += 1
                else:
                    return -1
            else:
                i += 1

        return count
```

---

## C++

```cpp
class Solution {
public:
    int minimumBuckets(string hamsters) {
        int n = hamsters.length();

        int count = 0;
        int i = 0;
        while (i < n) {
            if (hamsters[i] == 'H') {
                if (i + 1 < n && hamsters[i + 1] == '.') {
                    count++;
                    i += 3;
                } else if (i - 1 >= 0 && hamsters[i - 1] == '.') {
                    count++;
                    i += 1;
                } else {
                    return -1;
                }
            } else {
                i++;
            }
        }

        return count;
    }
};
```

---

## C

```c
#include <string.h>

int minimumBuckets(char* hamsters) {
    int n = (int)strlen(hamsters);

    int count = 0;
    int i = 0;
    while (i < n) {
        if (hamsters[i] == 'H') {
            if (i + 1 < n && hamsters[i + 1] == '.') {
                count++;
                i += 3;
            } else if (i - 1 >= 0 && hamsters[i - 1] == '.') {
                count++;
                i += 1;
            } else {
                return -1;
            }
        } else {
            i++;
        }
    }

    return count;
}
```
