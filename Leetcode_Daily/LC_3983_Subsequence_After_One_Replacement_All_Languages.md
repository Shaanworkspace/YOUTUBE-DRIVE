# LeetCode 3983 - Subsequence After One Replacement

---

## Java

```java
class Solution {
    public boolean canMakeSubsequence(String s, String t) {

        int n = s.length();
        int m = t.length();

        int[] prefixEnd = new int[n + 1];
        int[] suffixStart = new int[n + 1];

        prefixEnd[0] = -1;

        int j = 0;

        for (int i = 0; i < n; i++) {

            while (j < m && s.charAt(i) != t.charAt(j)) {
                j++;
            }

            if (j < m) {
                prefixEnd[i + 1] = j;
                j++;
            } else {
                prefixEnd[i + 1] = -1;
            }
        }

        suffixStart[n] = m;
        j = m - 1;

        for (int i = n - 1; i >= 0; i--) {

            while (j >= 0 && s.charAt(i) != t.charAt(j)) {
                j--;
            }

            if (j >= 0) {
                suffixStart[i] = j;
                j--;
            } else {
                suffixStart[i] = -1;
            }
        }

        for (int i = 0; i < n; i++) {

            int previousIndex = prefixEnd[i];
            int nextIndex = suffixStart[i + 1];

            if (i > 0 && previousIndex == -1) {
                continue;
            }

            if (nextIndex == -1) {
                continue;
            }

            if (nextIndex - previousIndex >= 2) {
                return true;
            }
        }

        return false;
    }
}
```

---

## Python

```python
class Solution:
    def canMakeSubsequence(self, s: str, t: str) -> bool:
        n = len(s)
        m = len(t)

        prefix_end = [-1] * (n + 1)
        suffix_start = [0] * (n + 1)

        prefix_end[0] = -1

        j = 0
        for i in range(n):
            while j < m and s[i] != t[j]:
                j += 1

            if j < m:
                prefix_end[i + 1] = j
                j += 1
            else:
                prefix_end[i + 1] = -1

        suffix_start[n] = m
        j = m - 1

        for i in range(n - 1, -1, -1):
            while j >= 0 and s[i] != t[j]:
                j -= 1

            if j >= 0:
                suffix_start[i] = j
                j -= 1
            else:
                suffix_start[i] = -1

        for i in range(n):
            previous_index = prefix_end[i]
            next_index = suffix_start[i + 1]

            if i > 0 and previous_index == -1:
                continue

            if next_index == -1:
                continue

            if next_index - previous_index >= 2:
                return True

        return False
```

---

## C++

```cpp
class Solution {
public:
    bool canMakeSubsequence(string s, string t) {
        int n = s.size();
        int m = t.size();

        vector<int> prefixEnd(n + 1);
        vector<int> suffixStart(n + 1);

        prefixEnd[0] = -1;

        int j = 0;
        for (int i = 0; i < n; i++) {
            while (j < m && s[i] != t[j]) {
                j++;
            }

            if (j < m) {
                prefixEnd[i + 1] = j;
                j++;
            } else {
                prefixEnd[i + 1] = -1;
            }
        }

        suffixStart[n] = m;
        j = m - 1;

        for (int i = n - 1; i >= 0; i--) {
            while (j >= 0 && s[i] != t[j]) {
                j--;
            }

            if (j >= 0) {
                suffixStart[i] = j;
                j--;
            } else {
                suffixStart[i] = -1;
            }
        }

        for (int i = 0; i < n; i++) {
            int previousIndex = prefixEnd[i];
            int nextIndex = suffixStart[i + 1];

            if (i > 0 && previousIndex == -1) {
                continue;
            }

            if (nextIndex == -1) {
                continue;
            }

            if (nextIndex - previousIndex >= 2) {
                return true;
            }
        }

        return false;
    }
};
```

---

## C

```c
#include <stdbool.h>
#include <stdlib.h>
#include <string.h>

bool canMakeSubsequence(char* s, char* t) {
    int n = (int)strlen(s);
    int m = (int)strlen(t);

    int* prefixEnd = (int*)malloc((n + 1) * sizeof(int));
    int* suffixStart = (int*)malloc((n + 1) * sizeof(int));

    prefixEnd[0] = -1;

    int j = 0;
    for (int i = 0; i < n; i++) {
        while (j < m && s[i] != t[j]) {
            j++;
        }

        if (j < m) {
            prefixEnd[i + 1] = j;
            j++;
        } else {
            prefixEnd[i + 1] = -1;
        }
    }

    suffixStart[n] = m;
    j = m - 1;

    for (int i = n - 1; i >= 0; i--) {
        while (j >= 0 && s[i] != t[j]) {
            j--;
        }

        if (j >= 0) {
            suffixStart[i] = j;
            j--;
        } else {
            suffixStart[i] = -1;
        }
    }

    bool result = false;

    for (int i = 0; i < n; i++) {
        int previousIndex = prefixEnd[i];
        int nextIndex = suffixStart[i + 1];

        if (i > 0 && previousIndex == -1) {
            continue;
        }

        if (nextIndex == -1) {
            continue;
        }

        if (nextIndex - previousIndex >= 2) {
            result = true;
            break;
        }
    }

    free(prefixEnd);
    free(suffixStart);

    return result;
}
```
