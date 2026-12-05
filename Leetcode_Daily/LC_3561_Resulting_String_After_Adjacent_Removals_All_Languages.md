# LeetCode 3561 - Resulting String After Adjacent Removals

---

## Java

```java
class Solution {
    public String resultingString(String s) {

        StringBuilder result = new StringBuilder();

        for (char ch : s.toCharArray()) { // O(n)

            if (result.length() > 0) {

                char prev = result.charAt(result.length() - 1);

                int diff = Math.abs(prev - ch);

                if (diff == 1 || diff == 25) {
                    result.deleteCharAt(result.length() - 1);
                    continue;
                }
            }

            result.append(ch);
        }

        return result.toString();
    }
}
```

---

## Python

```python
class Solution:
    def resultingString(self, s: str) -> str:
        result = []

        for ch in s:  # O(n)
            if result:
                prev = result[-1]
                diff = abs(ord(prev) - ord(ch))

                if diff == 1 or diff == 25:
                    result.pop()
                    continue

            result.append(ch)

        return "".join(result)
```

---

## C++

```cpp
class Solution {
public:
    string resultingString(string s) {
        string result;

        for (char ch : s) { // O(n)
            if (!result.empty()) {
                char prev = result.back();
                int diff = abs(prev - ch);

                if (diff == 1 || diff == 25) {
                    result.pop_back();
                    continue;
                }
            }

            result.push_back(ch);
        }

        return result;
    }
};
```

---

## C

```c
#include <stdlib.h>
#include <string.h>

char* resultingString(char* s) {
    int n = (int)strlen(s);
    char* result = (char*)malloc(n + 1);
    int top = 0;

    for (int i = 0; i < n; i++) { // O(n)
        char ch = s[i];

        if (top > 0) {
            int diff = result[top - 1] - ch;
            if (diff < 0) diff = -diff;

            if (diff == 1 || diff == 25) {
                top--;
                continue;
            }
        }

        result[top++] = ch;
    }

    result[top] = '\0';
    return result;
}
```
