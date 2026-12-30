# LeetCode 2053 - Kth Distinct String in an Array

[Problem](https://leetcode.com/problems/kth-distinct-string-in-an-array/)

Count each whole string, then scan the original array in order. Decrement `k` only for strings with frequency one. Return the string that brings `k` to zero, or `""` if the scan ends first.

For `n` strings and `u` different keys, the hash maps use O(n) expected time and O(u) space with the problem's five-character limit. C uses an O(n) open-addressed table. Its return value borrows an input string or points to an empty literal.

---

## Java

```java
class Solution {
    public String kthDistinct(String[] arr, int k) {

        HashMap<String, Integer> map = new HashMap<>();

        // Step 1: Store frequency of each string
        for (String str : arr) {
            map.put(str, map.getOrDefault(str, 0) + 1);
        }

        // Step 2: Find kth distinct string
        for (String str : arr) {
            if (map.get(str) == 1) {
                k--;

                if (k == 0) {
                    return str;
                }
            }
        }

        return "";
    }
}
```

---

## Python

```python
from collections import Counter
from typing import List

class Solution:
    def kthDistinct(self, arr: List[str], k: int) -> str:
        counts = Counter(arr)
        for word in arr:
            if counts[word] == 1:
                k -= 1
                if k == 0:
                    return word
        return ""
```

---

## C++

```cpp
#include <string>
#include <unordered_map>
#include <vector>

class Solution {
public:
    std::string kthDistinct(std::vector<std::string>& arr, int k) {
        std::unordered_map<std::string, int> counts;
        for (const auto& word : arr) ++counts[word];
        for (const auto& word : arr) {
            if (counts[word] == 1 && --k == 0) return word;
        }
        return "";
    }
};
```

---

## C

```c
#include <stdlib.h>
#include <string.h>

typedef struct {
    const char *key;
    int count;
} Entry;

static Entry *lookup(Entry *table, size_t capacity, const char *word) {
    unsigned hash = 0;
    for (const char *p = word; *p; ++p)
        hash = hash * 31u + (unsigned char)*p;
    size_t pos = hash % capacity;
    while (table[pos].key && strcmp(table[pos].key, word) != 0)
        pos = (pos + 1) % capacity;
    return &table[pos];
}

char *kthDistinct(char **arr, int arrSize, int k) {
    size_t capacity = 2 * arrSize + 1;
    Entry *table = calloc(capacity, sizeof *table);
    if (!table) return NULL;
    for (int i = 0; i < arrSize; ++i) {
        Entry *entry = lookup(table, capacity, arr[i]);
        entry->key = arr[i];
        ++entry->count;
    }
    char *answer = "";
    for (int i = 0; i < arrSize; ++i) {
        if (lookup(table, capacity, arr[i])->count == 1 && --k == 0) {
            answer = arr[i];
            break;
        }
    }
    free(table);
    return answer;
}
```
