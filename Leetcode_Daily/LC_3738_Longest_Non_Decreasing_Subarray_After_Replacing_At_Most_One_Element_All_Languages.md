# LeetCode 3738 - Longest Non-Decreasing Subarray After Replacing at Most One Element

---

## Java

```java
class Solution {
    public int longestSubarray(int[] nums) {
        int n = nums.length;

        int prevLen = 0;
        int result = 1;

        int i = 0;

        while (i < n) {
            int j = i;

            // Find the current non-decreasing subarray
            while (j + 1 < n && nums[j] <= nums[j + 1]) {
                j++;
            }

            int currLen = j - i + 1;

            // Case 1: Extend the current subarray by changing one element
            int extendedLen = Math.min(currLen + 1, n);
            result = Math.max(result, extendedLen);

            // Case 2: Check whether previous and current subarrays can merge
            if (i >= 2) {

                // Check if we can merge by changing the element on the left
                boolean canMergeFromLeft = nums[i - 2] <= nums[i];

                // Check if we can merge by changing the element on the right
                boolean canMergeFromRight = false;

                if (i + 1 < n) {
                    canMergeFromRight = nums[i - 1] <= nums[i + 1];
                }

                // Merge both subarrays if either condition is satisfied
                if (canMergeFromLeft || canMergeFromRight) {
                    int mergedLen = prevLen + currLen;
                    result = Math.max(result, mergedLen);
                }
            }

            // Store the current subarray length for the next iteration
            prevLen = currLen;

            // Move to the next subarray
            i = j + 1;
        }

        return result;
    }
}
```

---

## Python

```python
from typing import List

class Solution:
    def longestSubarray(self, nums: List[int]) -> int:
        n = len(nums)
        prev_len = 0
        result = 1
        i = 0

        while i < n:
            j = i

            # Find the current non-decreasing subarray
            while j + 1 < n and nums[j] <= nums[j + 1]:
                j += 1

            curr_len = j - i + 1

            # Case 1: Extend the current subarray by changing one element
            extended_len = min(curr_len + 1, n)
            result = max(result, extended_len)

            # Case 2: Check whether previous and current subarrays can merge
            if i >= 2:
                # Check if we can merge by changing the element on the left
                can_merge_from_left = nums[i - 2] <= nums[i]

                # Check if we can merge by changing the element on the right
                can_merge_from_right = False
                if i + 1 < n:
                    can_merge_from_right = nums[i - 1] <= nums[i + 1]

                # Merge both subarrays if either condition is satisfied
                if can_merge_from_left or can_merge_from_right:
                    merged_len = prev_len + curr_len
                    result = max(result, merged_len)

            # Store the current subarray length for the next iteration
            prev_len = curr_len

            # Move to the next subarray
            i = j + 1

        return result
```

---

## C++

```cpp
#include <vector>
#include <algorithm>
using namespace std;

class Solution {
public:
    int longestSubarray(vector<int>& nums) {
        int n = nums.size();
        int prevLen = 0;
        int result = 1;
        int i = 0;

        while (i < n) {
            int j = i;

            // Find the current non-decreasing subarray
            while (j + 1 < n && nums[j] <= nums[j + 1]) {
                j++;
            }

            int currLen = j - i + 1;

            // Case 1: Extend the current subarray by changing one element
            int extendedLen = min(currLen + 1, n);
            result = max(result, extendedLen);

            // Case 2: Check whether previous and current subarrays can merge
            if (i >= 2) {
                // Check if we can merge by changing the element on the left
                bool canMergeFromLeft = nums[i - 2] <= nums[i];

                // Check if we can merge by changing the element on the right
                bool canMergeFromRight = false;
                if (i + 1 < n) {
                    canMergeFromRight = nums[i - 1] <= nums[i + 1];
                }

                // Merge both subarrays if either condition is satisfied
                if (canMergeFromLeft || canMergeFromRight) {
                    int mergedLen = prevLen + currLen;
                    result = max(result, mergedLen);
                }
            }

            // Store the current subarray length for the next iteration
            prevLen = currLen;

            // Move to the next subarray
            i = j + 1;
        }

        return result;
    }
};
```

---

## C

```c
int longestSubarray(int* nums, int numsSize) {
    int n = numsSize;
    int prevLen = 0;
    int result = 1;
    int i = 0;

    while (i < n) {
        int j = i;

        // Find the current non-decreasing subarray
        while (j + 1 < n && nums[j] <= nums[j + 1]) {
            j++;
        }

        int currLen = j - i + 1;

        // Case 1: Extend the current subarray by changing one element
        int extendedLen = currLen + 1 < n ? currLen + 1 : n;
        if (extendedLen > result) result = extendedLen;

        // Case 2: Check whether previous and current subarrays can merge
        if (i >= 2) {
            // Check if we can merge by changing the element on the left
            int canMergeFromLeft = nums[i - 2] <= nums[i];

            // Check if we can merge by changing the element on the right
            int canMergeFromRight = 0;
            if (i + 1 < n) {
                canMergeFromRight = nums[i - 1] <= nums[i + 1];
            }

            // Merge both subarrays if either condition is satisfied
            if (canMergeFromLeft || canMergeFromRight) {
                int mergedLen = prevLen + currLen;
                if (mergedLen > result) result = mergedLen;
            }
        }

        // Store the current subarray length for the next iteration
        prevLen = currLen;

        // Move to the next subarray
        i = j + 1;
    }

    return result;
}
```
