# LeetCode 3842 - Toggle Light Bulbs

---

## Java

```java
class Solution {

    public List<Integer> toggleLightBulbs(List<Integer> bulbs) {
        boolean[] on = new boolean[101];
        List<Integer> ans = new ArrayList<>();
        for (int bulb : bulbs) {
            on[bulb] = !on[bulb];
        }
        for (int i = 1; i <= 100; ++i) {
            if (on[i]) {
                ans.add(i);
            }
        }
        return ans;
    }
}
```

---

## Python

```python
from typing import List


class Solution:
    def toggleLightBulbs(self, bulbs: List[int]) -> List[int]:
        on = [False] * 101
        ans = []
        for bulb in bulbs:
            on[bulb] = not on[bulb]
        for i in range(1, 101):
            if on[i]:
                ans.append(i)
        return ans
```

---

## C++

```cpp
#include <vector>
using namespace std;

class Solution {
public:
    vector<int> toggleLightBulbs(vector<int>& bulbs) {
        bool on[101] = {false};
        vector<int> ans;
        for (int bulb : bulbs) {
            on[bulb] = !on[bulb];
        }
        for (int i = 1; i <= 100; ++i) {
            if (on[i]) {
                ans.push_back(i);
            }
        }
        return ans;
    }
};
```

---

## C

```c
#include <stdlib.h>
#include <stdbool.h>

int* toggleLightBulbs(int* bulbs, int bulbsSize, int* returnSize) {
    bool on[101] = {false};
    for (int i = 0; i < bulbsSize; i++) {
        on[bulbs[i]] = !on[bulbs[i]];
    }
    int* ans = (int*)malloc(100 * sizeof(int));
    int count = 0;
    for (int i = 1; i <= 100; ++i) {
        if (on[i]) {
            ans[count++] = i;
        }
    }
    *returnSize = count;
    return ans;
}
```
