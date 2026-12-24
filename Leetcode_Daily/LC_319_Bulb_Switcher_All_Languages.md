# LeetCode 319 - Bulb Switcher

---

## Java

```java
class Solution {
    public int bulbSwitch(int n) {
        return (int) Math.sqrt(n);
    }
}
```

---

## Python

```python
import math

class Solution:
    def bulbSwitch(self, n: int) -> int:
        return math.isqrt(n)
```

---

## C++

```cpp
#include <cmath>

class Solution {
public:
    int bulbSwitch(int n) {
        return (int) sqrt(n);
    }
};
```

---

## C

```c
#include <math.h>

int bulbSwitch(int n) {
    return (int) sqrt(n);
}
```
