# LeetCode 1992 - Find All Groups of Farmland

---

## Java

```java
class Solution {
    public int[][] findFarmland(int[][] land) {

        int m = land.length;
        int n = land[0].length;

        List<int[]> result = new ArrayList<>();

        for (int row = 0; row < m; row++) {
            for (int col = 0; col < n; col++) {

                if (land[row][col] == 1) {

                    int startRow = row;
                    int startCol = col;

                    int endRow = row;
                    int endCol = col;

                    // Find the rightmost column
                    while (endCol + 1 < n &&
                           land[startRow][endCol + 1] == 1) {
                        endCol++;
                    }

                    // Find the bottommost row
                    while (endRow + 1 < m &&
                           land[endRow + 1][startCol] == 1) {
                        endRow++;
                    }

                    // Store the rectangle coordinates
                    result.add(new int[]{
                        startRow, startCol, endRow, endCol
                    });

                    // Mark the entire rectangle as visited
                    for (int i = startRow; i <= endRow; i++) {
                        for (int j = startCol; j <= endCol; j++) {
                            land[i][j] = 0;
                        }
                    }
                }
            }
        }

        return result.toArray(new int[result.size()][]);
    }
}
```

---

## Python

```python
from typing import List

class Solution:
    def findFarmland(self, land: List[List[int]]) -> List[List[int]]:
        m, n = len(land), len(land[0])

        result = []

        for row in range(m):
            for col in range(n):

                if land[row][col] == 1:

                    start_row, start_col = row, col
                    end_row, end_col = row, col

                    # Find the rightmost column
                    while end_col + 1 < n and land[start_row][end_col + 1] == 1:
                        end_col += 1

                    # Find the bottommost row
                    while end_row + 1 < m and land[end_row + 1][start_col] == 1:
                        end_row += 1

                    # Store the rectangle coordinates
                    result.append([start_row, start_col, end_row, end_col])

                    # Mark the entire rectangle as visited
                    for i in range(start_row, end_row + 1):
                        for j in range(start_col, end_col + 1):
                            land[i][j] = 0

        return result
```

---

## C++

```cpp
#include <vector>
using namespace std;

class Solution {
public:
    vector<vector<int>> findFarmland(vector<vector<int>>& land) {
        int m = land.size();
        int n = land[0].size();

        vector<vector<int>> result;

        for (int row = 0; row < m; row++) {
            for (int col = 0; col < n; col++) {

                if (land[row][col] == 1) {

                    int startRow = row;
                    int startCol = col;
                    int endRow = row;
                    int endCol = col;

                    // Find the rightmost column
                    while (endCol + 1 < n && land[startRow][endCol + 1] == 1) {
                        endCol++;
                    }

                    // Find the bottommost row
                    while (endRow + 1 < m && land[endRow + 1][startCol] == 1) {
                        endRow++;
                    }

                    // Store the rectangle coordinates
                    result.push_back({startRow, startCol, endRow, endCol});

                    // Mark the entire rectangle as visited
                    for (int i = startRow; i <= endRow; i++) {
                        for (int j = startCol; j <= endCol; j++) {
                            land[i][j] = 0;
                        }
                    }
                }
            }
        }

        return result;
    }
};
```

---

## C

```c
#include <stdlib.h>

int** findFarmland(int** land, int landSize, int* landColSize,
                   int* returnSize, int** returnColumnSizes) {

    int m = landSize;
    int n = landColSize[0];

    int capacity = m * n;

    int** result = (int**)malloc(sizeof(int*) * capacity);
    *returnColumnSizes = (int*)malloc(sizeof(int) * capacity);

    int count = 0;

    for (int row = 0; row < m; row++) {
        for (int col = 0; col < n; col++) {

            if (land[row][col] == 1) {

                int startRow = row;
                int startCol = col;
                int endRow = row;
                int endCol = col;

                // Find the rightmost column
                while (endCol + 1 < n && land[startRow][endCol + 1] == 1) {
                    endCol++;
                }

                // Find the bottommost row
                while (endRow + 1 < m && land[endRow + 1][startCol] == 1) {
                    endRow++;
                }

                // Store the rectangle coordinates
                result[count] = (int*)malloc(sizeof(int) * 4);
                result[count][0] = startRow;
                result[count][1] = startCol;
                result[count][2] = endRow;
                result[count][3] = endCol;

                (*returnColumnSizes)[count] = 4;
                count++;

                // Mark the entire rectangle as visited
                for (int i = startRow; i <= endRow; i++) {
                    for (int j = startCol; j <= endCol; j++) {
                        land[i][j] = 0;
                    }
                }
            }
        }
    }

    *returnSize = count;
    return result;
}
```
