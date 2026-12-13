# LeetCode 1844 - Replace All Digits with Characters

---

## Java

```java
class Solution {
    public String replaceDigits(String s) {

        char[] arr = s.toCharArray();

        for (int i = 1; i < arr.length; i += 2) {

            char previousCharacter = arr[i - 1];

            int digit = arr[i] - '0';

            char shiftedCharacter = (char) (previousCharacter + digit);

            arr[i] = shiftedCharacter;
        }

        return new String(arr);
    }
}
```

---

## Python

```python
class Solution:
    def replaceDigits(self, s: str) -> str:
        arr = list(s)

        for i in range(1, len(arr), 2):  # O(n)
            previous_character = arr[i - 1]
            digit = ord(arr[i]) - ord('0')
            arr[i] = chr(ord(previous_character) + digit)

        return "".join(arr)
```

---

## C++

```cpp
class Solution {
public:
    string replaceDigits(string s) {
        string arr = s;

        for (int i = 1; i < (int)arr.size(); i += 2) { // O(n)
            char previousCharacter = arr[i - 1];
            int digit = arr[i] - '0';
            arr[i] = (char)(previousCharacter + digit);
        }

        return arr;
    }
};
```

---

## C

```c
#include <stdlib.h>
#include <string.h>

char* replaceDigits(char* s) {
    int n = (int)strlen(s);
    char* arr = (char*)malloc(n + 1);
    strcpy(arr, s);

    for (int i = 1; i < n; i += 2) { // O(n)
        char previousCharacter = arr[i - 1];
        int digit = arr[i] - '0';
        arr[i] = (char)(previousCharacter + digit);
    }

    arr[n] = '\0';
    return arr;
}
```
