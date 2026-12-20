# LeetCode 2104 - Sum of Subarray Ranges

---

## Java

```java
class Solution {

    public long subArrayRanges(int[] nums) {
        int n = nums.length;
        long answer = 0;

        for (int left = 0; left < n; ++left) {
            int minVal = nums[left], maxVal = nums[left];
            for (int right = left; right < n; ++right) {
                minVal = Math.min(minVal, nums[right]);
                maxVal = Math.max(maxVal, nums[right]);
                answer += maxVal - minVal;
            }
        }
        return answer;
    }
}
```

---

## Python

```python
from typing import List

class Solution:
    def subArrayRanges(self, nums: List[int]) -> int:
        n = len(nums)
        answer = 0

        for left in range(n):
            min_val = nums[left]
            max_val = nums[left]

            for right in range(left, n):
                min_val = min(min_val, nums[right])
                max_val = max(max_val, nums[right])
                answer += max_val - min_val

        return answer
```

---

## C++

```cpp
#include <vector>
#include <algorithm>
using namespace std;

class Solution {
public:
    long long subArrayRanges(vector<int>& nums) {
        int n = nums.size();
        long long answer = 0;

        for (int left = 0; left < n; ++left) {
            int minVal = nums[left], maxVal = nums[left];

            for (int right = left; right < n; ++right) {
                minVal = min(minVal, nums[right]);
                maxVal = max(maxVal, nums[right]);
                answer += maxVal - minVal;
            }
        }

        return answer;
    }
};
```

---

## C

```c
long long subArrayRanges(int* nums, int numsSize) {
    long long answer = 0;

    for (int left = 0; left < numsSize; ++left) {
        int minVal = nums[left];
        int maxVal = nums[left];

        for (int right = left; right < numsSize; ++right) {
            if (nums[right] < minVal) minVal = nums[right];
            if (nums[right] > maxVal) maxVal = nums[right];

            answer += (long long)(maxVal - minVal);
        }
    }

    return answer;
}
```
