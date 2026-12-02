# LeetCode 1202 - Smallest String With Swaps

---

## Java

```java
class Solution {

    public String smallestStringWithSwaps(String s, List<List<Integer>> pairs) {

        int n = s.length();

        // Step 1: Create adjacency list
        List<List<Integer>> adj = new ArrayList<>();

        for (int i = 0; i < n; i++) {
            adj.add(new ArrayList<>());
        }

        // Step 2: Build the graph
        for (List<Integer> pair : pairs) {

            int a = pair.get(0);
            int b = pair.get(1);

            adj.get(a).add(b);
            adj.get(b).add(a);
        }

        boolean[] visited = new boolean[n];

        char[] result = s.toCharArray();

        // Step 3: Find connected components
        for (int i = 0; i < n; i++) {

            if (!visited[i]) {

                List<Integer> indices = new ArrayList<>();

                // Step 4: Perform DFS
                dfs(i, adj, visited, indices);

                // Step 5: Collect characters
                List<Character> chars = new ArrayList<>();

                for (int index : indices) {
                    chars.add(result[index]);
                }

                // Step 6: Sort indices and characters
                Collections.sort(indices);
                Collections.sort(chars);

                // Step 7: Place sorted characters
                for (int j = 0; j < indices.size(); j++) {

                    result[indices.get(j)] = chars.get(j);
                }
            }
        }

        // Step 8: Return the smallest string
        return new String(result);
    }

    // DFS function
    private void dfs(int node, List<List<Integer>> adj,
                     boolean[] visited, List<Integer> indices) {

        visited[node] = true;

        indices.add(node);

        for (int neighbour : adj.get(node)) {

            if (!visited[neighbour]) {

                dfs(neighbour, adj, visited, indices);
            }
        }
    }
}
```

---

## Python

```python
from collections import defaultdict
from typing import List

class Solution:
    def smallestStringWithSwaps(self, s: str, pairs: List[List[int]]) -> str:
        n = len(s)
        
        # Step 1: Create adjacency list
        adj = defaultdict(list)
        
        # Step 2: Build the graph
        for a, b in pairs:
            adj[a].append(b)
            adj[b].append(a)
        
        visited = [False] * n
        result = list(s)
        
        # Step 3: Find connected components
        for i in range(n):
            if not visited[i]:
                indices = []
                
                # Step 4: Perform DFS
                self.dfs(i, adj, visited, indices)
                
                # Step 5: Collect characters
                chars = [result[idx] for idx in indices]
                
                # Step 6: Sort indices and characters
                indices.sort()
                chars.sort()
                
                # Step 7: Place sorted characters
                for j, idx in enumerate(indices):
                    result[idx] = chars[j]
        
        # Step 8: Return the smallest string
        return "".join(result)
    
    def dfs(self, node: int, adj: defaultdict, visited: List[bool], indices: List[int]) -> None:
        visited[node] = True
        indices.append(node)
        
        for neighbour in adj[node]:
            if not visited[neighbour]:
                self.dfs(neighbour, adj, visited, indices)
```

---

## C++

```cpp
#include <vector>
#include <string>
#include <algorithm>
using namespace std;

class Solution {
public:
    string smallestStringWithSwaps(string s, vector<vector<int>>& pairs) {
        int n = s.length();
        
        // Step 1: Create adjacency list
        vector<vector<int>> adj(n);
        
        // Step 2: Build the graph
        for (auto& pair : pairs) {
            int a = pair[0];
            int b = pair[1];
            adj[a].push_back(b);
            adj[b].push_back(a);
        }
        
        vector<bool> visited(n, false);
        string result = s;
        
        // Step 3: Find connected components
        for (int i = 0; i < n; i++) {
            if (!visited[i]) {
                vector<int> indices;
                
                // Step 4: Perform DFS
                dfs(i, adj, visited, indices);
                
                // Step 5: Collect characters
                vector<char> chars;
                for (int idx : indices) {
                    chars.push_back(result[idx]);
                }
                
                // Step 6: Sort indices and characters
                sort(indices.begin(), indices.end());
                sort(chars.begin(), chars.end());
                
                // Step 7: Place sorted characters
                for (int j = 0; j < indices.size(); j++) {
                    result[indices[j]] = chars[j];
                }
            }
        }
        
        // Step 8: Return the smallest string
        return result;
    }
    
private:
    void dfs(int node, vector<vector<int>>& adj, vector<bool>& visited, vector<int>& indices) {
        visited[node] = true;
        indices.push_back(node);
        
        for (int neighbour : adj[node]) {
            if (!visited[neighbour]) {
                dfs(neighbour, adj, visited, indices);
            }
        }
    }
};
```

---

## C

```c
#include <stdlib.h>
#include <string.h>

#define MAX_N 100005

// Adjacency list structure
typedef struct Node {
    int val;
    struct Node* next;
} Node;

Node* adj[MAX_N];
int visited[MAX_N];
int indices[MAX_N];
int idx_count;
char chars[MAX_N];
int char_count;

void addEdge(int u, int v) {
    Node* newNode = (Node*)malloc(sizeof(Node));
    newNode->val = v;
    newNode->next = adj[u];
    adj[u] = newNode;
}

void dfs(int node) {
    visited[node] = 1;
    indices[idx_count++] = node;
    
    for (Node* curr = adj[node]; curr != NULL; curr = curr->next) {
        if (!visited[curr->val]) {
            dfs(curr->val);
        }
    }
}

int compareInt(const void* a, const void* b) {
    return (*(int*)a - *(int*)b);
}

int compareChar(const void* a, const void* b) {
    return (*(char*)a - *(char*)b);
}

char* smallestStringWithSwaps(char* s, int** pairs, int pairsSize, int* pairsColSize) {
    int n = strlen(s);
    
    // Initialize adjacency list
    for (int i = 0; i < n; i++) {
        adj[i] = NULL;
        visited[i] = 0;
    }
    
    // Build the graph
    for (int i = 0; i < pairsSize; i++) {
        int a = pairs[i][0];
        int b = pairs[i][1];
        addEdge(a, b);
        addEdge(b, a);
    }
    
    char* result = (char*)malloc(n + 1);
    strcpy(result, s);
    
    // Find connected components
    for (int i = 0; i < n; i++) {
        if (!visited[i]) {
            idx_count = 0;
            char_count = 0;
            
            // Perform DFS
            dfs(i);
            
            // Collect characters
            for (int j = 0; j < idx_count; j++) {
                chars[char_count++] = result[indices[j]];
            }
            
            // Sort indices and characters
            qsort(indices, idx_count, sizeof(int), compareInt);
            qsort(chars, char_count, sizeof(char), compareChar);
            
            // Place sorted characters
            for (int j = 0; j < idx_count; j++) {
                result[indices[j]] = chars[j];
            }
        }
    }
    
    result[n] = '\0';
    
    // Free adjacency list
    for (int i = 0; i < n; i++) {
        Node* curr = adj[i];
        while (curr != NULL) {
            Node* temp = curr;
            curr = curr->next;
            free(temp);
        }
    }
    
    return result;
}
```