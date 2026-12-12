# LeetCode 3732 - Maximum Product of Three Elements After One Replacement

---

## Java

```java
class Solution {
    public long maxProduct(int[] nums) {

        for (int i = 0; i < nums.length; i++) {
            nums[i] = Math.abs(nums[i]);
        }

        int first = 0;
        int second = 0;

        for (int num : nums) {
            if (num >= first) {
                second = first;
                first = num;
            } 
            else if (num > second) {
                second = num;
            }
        }

        long answer = (long) first * second;
        answer = answer * 100000;

        return answer;
    }
}
```

---

## Python

```python
from typing import List

class Solution:
    def maxProduct(self, nums: List[int]) -> int:
        for i in range(len(nums)):
            nums[i] = abs(nums[i])

        first = 0
        second = 0

        for num in nums:
            if num >= first:
                second = first
                first = num
            elif num > second:
                second = num

        answer = first * second
        answer = answer * 100000

        return answer
```

---

## C++

```cpp
class Solution {
public:
    long long maxProduct(vector<int>& nums) {
        for (int i = 0; i < (int)nums.size(); i++) {
            nums[i] = abs(nums[i]);
        }

        int first = 0;
        int second = 0;

        for (int num : nums) {
            if (num >= first) {
                second = first;
                first = num;
            } else if (num > second) {
                second = num;
            }
        }

        long long answer = (long long)first * second;
        answer = answer * 100000LL;

        return answer;
    }
};
```

---

## C

```c
#include <stdlib.h>

long long maxProduct(int* nums, int numsSize) {
    for (int i = 0; i < numsSize; i++) {
        if (nums[i] < 0) nums[i] = -nums[i];
    }

    long long first = 0;
    long long second = 0;

    for (int i = 0; i < numsSize; i++) {
        long long num = nums[i];

        if (num >= first) {
            second = first;
            first = num;
        } else if (num > second) {
            second = num;
        }
    }

    long long answer = first * second;
    answer = answer * 100000LL;

    return answer;
}
```
