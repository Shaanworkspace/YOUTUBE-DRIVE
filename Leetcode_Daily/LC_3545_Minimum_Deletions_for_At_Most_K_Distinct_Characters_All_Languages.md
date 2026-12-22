# LeetCode 3545 - Minimum Deletions for At Most K Distinct Characters

---

## Java

```java
class Solution {

    public int minDeletion(String s, int k) {
        int[] cnt = new int[26];
        for (int i = 0; i < s.length(); i++) {
            cnt[s.charAt(i) - 'a']++;
        }
        Arrays.sort(cnt);
        int sum = 0;
        for (int i = 0; i < 26 - k; i++) {
            sum += cnt[i];
        }
        return sum;
    }
}
```

---

## Python

```python
class Solution:
    def minDeletion(self, s: str, k: int) -> int:
        cnt = [0] * 26
        for ch in s:
            cnt[ord(ch) - ord('a')] += 1
        cnt.sort()
        limit = max(0, 26 - k)
        return sum(cnt[:limit])
```

---

## C++

```cpp
class Solution {
public:
    int minDeletion(string s, int k) {
        int cnt[26] = {0};
        for (char ch : s) {
            cnt[ch - 'a']++;
        }
        sort(cnt, cnt + 26);
        int sum = 0;
        for (int i = 0; i < 26 - k; i++) {
            sum += cnt[i];
        }
        return sum;
    }
};
```

---

## C

```c
#include <stdlib.h>
#include <string.h>

int compareInt(const void* a, const void* b) {
    return (*(int*)a - *(int*)b);
}

int minDeletion(char* s, int k) {
    int cnt[26] = {0};
    int n = (int)strlen(s);

    for (int i = 0; i < n; i++) {
        cnt[s[i] - 'a']++;
    }

    qsort(cnt, 26, sizeof(int), compareInt);

    int sum = 0;
    for (int i = 0; i < 26 - k; i++) {
        sum += cnt[i];
    }
    return sum;
}
```
