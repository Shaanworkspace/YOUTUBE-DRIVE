# LeetCode 3964 - Minimum Lights to Illuminate a Road

---

## Java

```java
class Solution {
    public int minLights(int[] lights) {
        int n = lights.length;
        int[] difference = new int[n + 1];

        // Step 1: Record existing bulbs' coverage
        for (int i = 0; i < n; i++) {
            if (lights[i] > 0) {
                int start = Math.max(0, i - lights[i]);
                int end = Math.min(n - 1, i + lights[i]);

                difference[start]++;
                difference[end + 1]--;
            }
        }

        // Step 2: Calculate prefix sum
        for (int i = 1; i < n; i++) {
            difference[i] += difference[i - 1];
        }

        // Step 3: Place additional bulbs using Greedy
        int additionalBulbs = 0;
        int i = 0;

        while (i < n) {
            if (difference[i] > 0) {
                i++;
            } else {
                additionalBulbs++;
                i += 3;
            }
        }

        return additionalBulbs;
    }
}
```

---

## Python

```python
from typing import List


class Solution:
    def minLights(self, lights: List[int]) -> int:
        n = len(lights)
        difference = [0] * (n + 1)

        # Step 1: Record existing bulbs' coverage
        for i in range(n):
            if lights[i] > 0:
                start = max(0, i - lights[i])
                end = min(n - 1, i + lights[i])

                difference[start] += 1
                difference[end + 1] -= 1

        # Step 2: Calculate prefix sum
        for i in range(1, n):
            difference[i] += difference[i - 1]

        # Step 3: Place additional bulbs using Greedy
        additional_bulbs = 0
        i = 0

        while i < n:
            if difference[i] > 0:
                i += 1
            else:
                additional_bulbs += 1
                i += 3

        return additional_bulbs
```

---

## C++

```cpp
class Solution {
public:
    int minLights(vector<int>& lights) {
        int n = lights.size();
        vector<int> difference(n + 1, 0);

        // Step 1: Record existing bulbs' coverage
        for (int i = 0; i < n; i++) {
            if (lights[i] > 0) {
                int start = max(0, i - lights[i]);
                int end = min(n - 1, i + lights[i]);

                difference[start]++;
                difference[end + 1]--;
            }
        }

        // Step 2: Calculate prefix sum
        for (int i = 1; i < n; i++) {
            difference[i] += difference[i - 1];
        }

        // Step 3: Place additional bulbs using Greedy
        int additionalBulbs = 0;
        int i = 0;

        while (i < n) {
            if (difference[i] > 0) {
                i++;
            } else {
                additionalBulbs++;
                i += 3;
            }
        }

        return additionalBulbs;
    }
};
```

---

## C

```c
#include <stdlib.h>

int minLights(int* lights, int lightsSize) {
    int n = lightsSize;
    int* difference = (int*)calloc(n + 1, sizeof(int));

    // Step 1: Record existing bulbs' coverage
    for (int i = 0; i < n; i++) {
        if (lights[i] > 0) {
            int start = i - lights[i];
            if (start < 0) start = 0;

            int end = i + lights[i];
            if (end > n - 1) end = n - 1;

            difference[start]++;
            difference[end + 1]--;
        }
    }

    // Step 2: Calculate prefix sum
    for (int i = 1; i < n; i++) {
        difference[i] += difference[i - 1];
    }

    // Step 3: Place additional bulbs using Greedy
    int additionalBulbs = 0;
    int i = 0;

    while (i < n) {
        if (difference[i] > 0) {
            i++;
        } else {
            additionalBulbs++;
            i += 3;
        }
    }

    free(difference);
    return additionalBulbs;
}
```
