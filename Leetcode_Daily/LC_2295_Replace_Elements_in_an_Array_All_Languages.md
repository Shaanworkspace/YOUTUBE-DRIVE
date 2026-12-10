# LeetCode 2295 - Replace Elements in an Array

---

## Java

```java
class Solution {
    public int[] arrayChange(int[] nums, int[][] operations) {

        HashMap<Integer, Integer> map = new HashMap<>();

        // Step 1: Store each number with its index
        for (int i = 0; i < nums.length; i++) {
            map.put(nums[i], i);
        }

        // Step 2: Process all operations
        for (int[] operation : operations) {

            int oldValue = operation[0];
            int newValue = operation[1];

            // Step 3: Find the index of oldValue
            int index = map.get(oldValue);

            // Step 4: Update the array
            nums[index] = newValue;

            // Step 5: Update the HashMap
            map.remove(oldValue);
            map.put(newValue, index);
        }

        // Step 6: Return the updated array
        return nums;
    }
}
```

---

## Python

```python
from typing import List

class Solution:
    def arrayChange(self, nums: List[int], operations: List[List[int]]) -> List[int]:

        # Step 1: Store each number with its index
        index_map = {value: i for i, value in enumerate(nums)}

        # Step 2: Process all operations
        for old_value, new_value in operations:

            # Step 3: Find the index of oldValue
            index = index_map[old_value]

            # Step 4: Update the array
            nums[index] = new_value

            # Step 5: Update the HashMap
            del index_map[old_value]
            index_map[new_value] = index

        # Step 6: Return the updated array
        return nums
```

---

## C++

```cpp
#include <vector>
#include <unordered_map>
using namespace std;

class Solution {
public:
    vector<int> arrayChange(vector<int>& nums, vector<vector<int>>& operations) {

        // Step 1: Store each number with its index
        unordered_map<int, int> indexMap;
        for (int i = 0; i < (int)nums.size(); i++) {
            indexMap[nums[i]] = i;
        }

        // Step 2: Process all operations
        for (auto& operation : operations) {

            int oldValue = operation[0];
            int newValue = operation[1];

            // Step 3: Find the index of oldValue
            int index = indexMap[oldValue];

            // Step 4: Update the array
            nums[index] = newValue;

            // Step 5: Update the HashMap
            indexMap.erase(oldValue);
            indexMap[newValue] = index;
        }

        // Step 6: Return the updated array
        return nums;
    }
};
```

---

## C

```c
#include <stdlib.h>
#include <string.h>

#define MAX_VALUE 1000000

int* arrayChange(int* nums, int numsSize,
                 int** operations, int operationsSize, int* operationsColSize,
                 int* returnSize) {

    // Step 1: value -> index table (values are distinct, max 10^6)
    int* position = (int*)malloc((MAX_VALUE + 1) * sizeof(int));
    for (int i = 0; i <= MAX_VALUE; i++) position[i] = -1;

    for (int i = 0; i < numsSize; i++) {
        position[nums[i]] = i;
    }

    // Step 2: Process all operations
    for (int i = 0; i < operationsSize; i++) {

        int oldValue = operations[i][0];
        int newValue = operations[i][1];

        // Step 3: Find the index of oldValue
        int index = position[oldValue];

        // Step 4: Update the array
        nums[index] = newValue;

        // Step 5: Update the table
        position[oldValue] = -1;
        position[newValue] = index;
    }

    free(position);

    // Step 6: Return the updated array
    *returnSize = numsSize;
    return nums;
}
```
