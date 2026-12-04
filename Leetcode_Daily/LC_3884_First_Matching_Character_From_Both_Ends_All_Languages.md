# LeetCode 3884 - First Matching Character From Both Ends

---

## Java

```java
class Solution {
    public int firstMatchingIndex(String s) {
        
        int n = s.length();

        for (int i = 0; i <= n/2; i++) { //O(n)
            
            if (s.charAt(i) == s.charAt(n - i - 1)) {
                return i;
            }
        }

        return -1;
    }
}
```

---

## Python

```python
class Solution:
    def firstMatchingIndex(self, s: str) -> int:
        n = len(s)

        for i in range(n // 2 + 1):  # O(n)
            if s[i] == s[n - i - 1]:
                return i

        return -1
```

---

## C++

```cpp
class Solution {
public:
    int firstMatchingIndex(string s) {
        int n = s.length();

        for (int i = 0; i <= n / 2; i++) { // O(n)
            if (s[i] == s[n - i - 1]) {
                return i;
            }
        }

        return -1;
    }
};
```

---

## C

```c
#include <string.h>

int firstMatchingIndex(char* s) {
    int n = (int)strlen(s);

    for (int i = 0; i <= n / 2; i++) { // O(n)
        if (s[i] == s[n - i - 1]) {
            return i;
        }
    }

    return -1;
}
```
