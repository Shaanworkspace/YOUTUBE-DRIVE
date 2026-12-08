# LeetCode 2256 - Minimum Average Difference

---

## Java

```java
class Solution {
    public int minimumAverageDifference(int[] nums) {

        int n = nums.length;

        // Step 1: Calculate the total sum of the array
        long totalSum = 0;

        for (int i = 0; i < n; i++) {
            totalSum += nums[i];
        }

        // Step 2: Initialize left and right sums
        long leftSum = 0;
        long rightSum = 0;

        int minimumDifference = Integer.MAX_VALUE;
        int resultIndex = -1;

        // Step 3: Traverse the array
        for (int i = 0; i < n; i++) {

            // Add current element to the left sum
            leftSum += nums[i];

            // Calculate the right sum
            rightSum = totalSum - leftSum;

            // Number of elements on the left and right
            int leftCount = i + 1;
            int rightCount = n - leftCount;

            // Calculate left average
            long leftAverage = leftSum / leftCount;

            // Calculate right average
            // If no elements are on the right, average is 0
            long rightAverage = (rightCount == 0)
                                ? 0
                                : rightSum / rightCount;

            // Calculate absolute difference
            int currentDifference = (int) Math.abs(leftAverage - rightAverage);

            // Update minimum difference and its index
            if (currentDifference < minimumDifference) {

                minimumDifference = currentDifference;
                resultIndex = i;
            }
        }

        return resultIndex;
    }
}
```

---

## Python

```python
class Solution:
    def minimumAverageDifference(self, nums: List[int]) -> int:

        n = len(nums)

        # Step 1: Total sum of the array
        total_sum = sum(nums)

        # Step 2: Left sum starts empty
        left_sum = 0

        min_difference = float('inf')
        result_index = -1

        # Step 3: Traverse the array
        for i in range(n):

            left_sum += nums[i]
            right_sum = total_sum - left_sum

            left_count = i + 1
            right_count = n - left_count

            left_average = left_sum // left_count
            right_average = 0 if right_count == 0 else right_sum // right_count

            current_difference = abs(left_average - right_average)

            if current_difference < min_difference:
                min_difference = current_difference
                result_index = i

        return result_index
```

---

## C++

```cpp
class Solution {
public:
    int minimumAverageDifference(vector<int>& nums) {

        int n = nums.size();

        // Step 1: Total sum of the array
        long long totalSum = 0;
        for (int i = 0; i < n; i++) {
            totalSum += nums[i];
        }

        // Step 2: Left sum starts empty
        long long leftSum = 0;

        long long minimumDifference = LLONG_MAX;
        int resultIndex = -1;

        // Step 3: Traverse the array
        for (int i = 0; i < n; i++) {

            leftSum += nums[i];
            long long rightSum = totalSum - leftSum;

            int leftCount = i + 1;
            int rightCount = n - leftCount;

            long long leftAverage = leftSum / leftCount;
            long long rightAverage = (rightCount == 0) ? 0 : rightSum / rightCount;

            long long currentDifference = llabs(leftAverage - rightAverage);

            if (currentDifference < minimumDifference) {
                minimumDifference = currentDifference;
                resultIndex = i;
            }
        }

        return resultIndex;
    }
};
```

---

## C

```c
#include <stdlib.h>
#include <limits.h>

int minimumAverageDifference(int* nums, int numsSize) {

    int n = numsSize;

    /* Step 1: Total sum of the array */
    long long totalSum = 0;
    for (int i = 0; i < n; i++) {
        totalSum += nums[i];
    }

    /* Step 2: Left sum starts empty */
    long long leftSum = 0;

    long long minimumDifference = LLONG_MAX;
    int resultIndex = -1;

    /* Step 3: Traverse the array */
    for (int i = 0; i < n; i++) {

        leftSum += nums[i];
        long long rightSum = totalSum - leftSum;

        int leftCount = i + 1;
        int rightCount = n - leftCount;

        long long leftAverage = leftSum / leftCount;
        long long rightAverage = (rightCount == 0) ? 0 : rightSum / rightCount;

        long long currentDifference = llabs(leftAverage - rightAverage);

        if (currentDifference < minimumDifference) {
            minimumDifference = currentDifference;
            resultIndex = i;
        }
    }

    return resultIndex;
}
```
