# LeetCode 2301 - Match Substring After Replacement

---

## Java

```java
class Solution {
    public boolean matchReplacement(String s, String sub, char[][] mappings) {
        int m = s.length();
        int n = sub.length();

        Map<Character, Set<Character>> mp = new HashMap<>(); 
        for (char[] mapping : mappings) {
            char from = mapping[0];
            char to = mapping[1];

            mp.computeIfAbsent(from, k -> new HashSet<>()).add(to);
        }

        for (int i = 0; i <= m - n; i++) {
            boolean found = true;

            for (int j = 0; j < n; j++) {
                char c1 = sub.charAt(j);
                char c2 = s.charAt(i + j);

                if (c1 != c2 && !mp.getOrDefault(c1, Collections.emptySet()).contains(c2)) {
                    found = false;
                    break;
                }
            }

            if (found)
                return true;
        }

        return false;
    }
}
```

---

## Python

```python
class Solution:
    def matchReplacement(self, s: str, sub: str, mappings: List[List[str]]) -> bool:
        m = len(s)
        n = len(sub)

        mp = {}
        for old, new in mappings:
            mp.setdefault(old, set()).add(new)

        for i in range(m - n + 1):
            found = True

            for j in range(n):
                c1 = sub[j]
                c2 = s[i + j]

                if c1 != c2 and c2 not in mp.get(c1, set()):
                    found = False
                    break

            if found:
                return True

        return False
```

---

## C++

```cpp
class Solution {
public:
    bool matchReplacement(string s, string sub, vector<vector<char>>& mappings) {
        int m = s.length();
        int n = sub.length();

        unordered_map<char, unordered_set<char>> mp;
        for (auto& mapping : mappings) {
            mp[mapping[0]].insert(mapping[1]);
        }

        for (int i = 0; i <= m - n; i++) {
            bool found = true;

            for (int j = 0; j < n; j++) {
                char c1 = sub[j];
                char c2 = s[i + j];

                if (c1 != c2 && mp[c1].find(c2) == mp[c1].end()) {
                    found = false;
                    break;
                }
            }

            if (found) return true;
        }

        return false;
    }
};
```

---

## C

```c
#include <stdbool.h>
#include <string.h>

bool matchReplacement(char* s, char* sub, char** mappings, int mappingsSize, int* mappingsColSize) {
    int m = (int)strlen(s);
    int n = (int)strlen(sub);

    bool map[128][128] = {false};
    for (int i = 0; i < mappingsSize; i++) {
        unsigned char from = (unsigned char)mappings[i][0];
        unsigned char to = (unsigned char)mappings[i][1];
        map[from][to] = true;
    }

    for (int i = 0; i <= m - n; i++) {
        bool found = true;

        for (int j = 0; j < n; j++) {
            unsigned char c1 = (unsigned char)sub[j];
            unsigned char c2 = (unsigned char)s[i + j];

            if (c1 != c2 && !map[c1][c2]) {
                found = false;
                break;
            }
        }

        if (found) return true;
    }

    return false;
}
```
