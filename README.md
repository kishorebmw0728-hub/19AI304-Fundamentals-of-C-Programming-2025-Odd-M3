# 19AI304-Fundamentals-of-C-Programming-2025-Odd-M3
# IAPR-3- Module 3 - FoC
## 5. Implementation of one-dimensional array and multidimensional array.
## 6. Implementation of string manipulation.
# Ex.No:11
  Formulate a C program to convert a given decimal number into its binary equivalent and display it.
# Date : 
# Aim:
To formulate a C program to convert a decimal number into its binary equivalent and display it.
# Algorithm:
### Step 1:
  Start
### Step 2: 
  Include the standard input-output library: #include<stdio.h>.
### Step 3: 
  Declare variables: num (input number), rem (remainder), binary[] (array to store binary digits), and loop counters i and k.
### Step 4: 
  Read the decimal number from the user.
### Step 5: 
  Initialize i = 0.
### Step 6: 
  Repeat while num > 0:
  Divide num by 2 and store the remainder in binary[i].
  Increment i.
  Update num = num / 2.
### Step 7: 
  Display the binary digits in reverse order (from i-1 down to 0).
### Step 8: 
   Stop
# Program:
#include <stdio.h>

int main() {
    int num, rem, binary[32];
    int i = 0, k;

    printf("Enter a decimal number: ");
    scanf("%d", &num);

    if (num == 0) {
        printf("Binary equivalent: 0\n");
        return 0;
    }

    if (num < 0) {
        printf("Negative numbers are not supported in this basic conversion.\n");
        return 0;
    }

    while (num > 0) {
        rem = num % 2;
        binary[i] = rem;
        i++;
        num = num / 2;
    }

    printf("Binary equivalent: ");
    for (k = i - 1; k >= 0; k--) {
        printf("%d", binary[k]);
    }
    printf("\n");

    return 0;
}
# Output:
<img width="302" height="75" alt="image" src="https://github.com/user-attachments/assets/222b2ada-7710-464d-9d62-5d882d8dc6f1" />
<img width="292" height="88" alt="image" src="https://github.com/user-attachments/assets/4e427e0d-b6fe-4e11-9f7c-571acdbb2328" />


# Result: 
Thus, the program was implemented and executed successfully, and the required output was obtained.


# 19AI304-Fundamentals-of-C-Programming-2025-Odd-M3
# IAPR-3- Module 3 - FoC
# Ex.No:12
  Develop a C program to read a matrix and find its saddle point. A saddle point is an element that is the minimum in its row and also the maximum in its column. If such an element exists, display its position and value.
# Date : 
# Aim:
  To develop a C program that inputs a matrix, checks each row for its minimum element, verifies whether that element is also the maximum in its corresponding column, and displays the saddle point and its position if it exists.
# Algorithm:
### Step 1:
  Start
### Step 2: 
  Include the standard input-output library: #include<stdio.h>.
### Step 3: 
 Declare variables i, j, k, m, min, max and a position array pos[2][2].
### Step 4: 
 Read the order of the square matrix m.
### Step 5: 
 Declare an m × m matrix and read its elements.
### Step 6: 
 Display the matrix.
### Step 7: 
   For each row `i` from `0` to `m−1`:
- **Step 7.1:** Set `min` as the first element of the row.  
- **Step 7.2:** Scan the row to find its minimum element and store its position in `pos[0]`.  
- **Step 7.3:** Let `j` be the column of this minimum element.  
- **Step 7.4:** Set `max` as the first element of column `j`.  
- **Step 7.5:** Scan column `j` to find its maximum element and store its position in `pos[1]`.  
### Step 8: 
  Check if the row minimum equals the column maximum:
- If `min == max` **and their positions match**, then the element is a **saddle point**.
- Print the saddle point value and its position.
### Step 9: 
  Stop
# Program:
#include <stdio.h>

#define MAX 10

int main() {
    int rows, cols;
    int matrix[MAX][MAX];
    int i, j, k;
    int found = 0;

    printf("Enter number of rows and columns: ");
    scanf("%d %d", &rows, &cols);

    if (rows <= 0 || cols <= 0 || rows > MAX || cols > MAX) {
        printf("Invalid matrix dimensions.\n");
        return 0;
    }

    printf("Enter the elements of the matrix:\n");
    for (i = 0; i < rows; i++) {
        for (j = 0; j < cols; j++) {
            scanf("%d", &matrix[i][j]);
        }
    }

    for (i = 0; i < rows; i++) {
        int rowMin = matrix[i][0];
        int colIdx = 0;

        // Find the minimum element in row i
        for (j = 1; j < cols; j++) {
            if (matrix[i][j] < rowMin) {
                rowMin = matrix[i][j];
                colIdx = j;
            }
        }

        // Check if rowMin is also the maximum in column colIdx
        int isMaxInCol = 1;
        for (k = 0; k < rows; k++) {
            if (matrix[k][colIdx] > rowMin) {
                isMaxInCol = 0;
                break;
            }
        }

        if (isMaxInCol) {
            printf("Saddle point: %d at position (%d, %d)\n", rowMin, i + 1, colIdx + 1);
            found = 1;
        }
    }

    if (!found) {
        printf("No saddle point found in the matrix.\n");
    }

    return 0;
}
# Output:
<img width="360" height="158" alt="image" src="https://github.com/user-attachments/assets/b5a7df2f-d3e3-43f8-bc99-73fa5e5f47dc" />
<img width="363" height="172" alt="image" src="https://github.com/user-attachments/assets/48e8f023-d6f9-4a9a-9d4e-573db34e06c2" />


# Result: 
Thus, the program was implemented and executed successfully, and the required output was obtained.


# 19AI304-Fundamentals-of-C-Programming-2025-Odd-M3
# IAPR-3- Module 3 - FoC
# Ex.No:13
  Formulate a C program to reverse a string entered by the user and display the reversed string.
# Date : 
# Aim:
  To formulate a C program that reads a string from the user, reverses it, and prints the reversed string.
# Algorithm:
### Step 1:
  Start
### Step 2: 
  Include the standard input-output library: #include<stdio.h>.
### Step 3: 
  Declare two character arrays: `s` to store the input string and `d` to store the reversed string.
### Step 4: 
  Read the string from the user using `scanf("%[^\n]s", s);`
### Step 5: 
  Find the length of the string `s` by traversing it until the null character `'\0'` is encountered.
### Step 6: 
  Initialize a counter `j` for the reversed string.
### Step 7: 
  Copy characters from the end of `s` to the beginning of `d` using a loop until all characters are copied in reverse order.
### Step 8: 
  Terminate the reversed string `d` with the null character `'\0'`.
### Step 9: 
  Print the reversed string.
### Step 10: 
  Stop
# Program:
#include <stdio.h>

int main() {
    char s[100], d[100];
    int len = 0, i, j = 0;

    printf("Enter a string: ");
    scanf(" %99[^\n]", s);

    // Step 5: Find the length of s until '\0'
    while (s[len] != '\0') {
        len++;
    }

    // Step 6-7: Copy characters from end of s to beginning of d
    for (i = len - 1; i >= 0; i--) {
        d[j] = s[i];
        j++;
    }

    // Step 8: Null-terminate d
    d[j] = '\0';

    // Step 9: Print the reversed string
    printf("Reversed string: %s\n", d);

    return 0;
}
# Output:
<img width="287" height="71" alt="image" src="https://github.com/user-attachments/assets/703130ec-d8be-4fec-84b1-ccfe4c553a9f" />

# Result: 
Thus, the program was implemented and executed successfully, and the required output was obtained.

# 19AI304-Fundamentals-of-C-Programming-2025-Odd-M3
# IAPR-3- Module 3 - FoC
# Ex.No:14
  Formulate a C program to count the frequency of each character in a given string and display the count of every character.
# Date : 
# Aim:
  To formulate a C program that accepts a string from the user and calculates the frequency of each character in the string.
# Algorithm:
### Step 1:
  Start
### Step 2: 
  Include the standard input-output library: #include<stdio.h>.
### Step 3: 
  Declare a character array `s[100]` to store the input string, an integer array `visited[256]` initialized to `0`, and variables `i`, `n`, and `count`.
### Step 4: 
  Read the string from the user using `scanf("%[^\n]", s);`
### Step 5: 
  Calculate the length of the string using `strlen(s)` and store it in `n`.
### Step 6: 
 For each character `s[i]` in the string (from `i = 0` to `n - 1`):
 - If `visited[(unsigned char)s[i]] == 0` (character not yet counted):  
  - Initialize `count = 0`.  
  - Loop through the string again and increment `count` for every occurrence of `s[i]`.  
  - Print `s[i]` and its count.  
  - Set `visited[(unsigned char)s[i]] = 1` to mark it as counted.
### Step 7: 
  Repeat Step 6 for all characters.
### Step 8:
  Stop
# Program:
#include <stdio.h>
#include <string.h>

int main() {
    char s[100];
    int visited[256] = {0};
    int i, j, n, count;

    printf("Enter a string: ");
    scanf(" %99[^\n]", s);

    n = (int)strlen(s);

    for (i = 0; i < n; i++) {
        unsigned char ch = (unsigned char)s[i];
        if (visited[ch] == 0) {
            count = 0;
            for (j = 0; j < n; j++) {
                if (s[j] == s[i]) {
                    count++;
                }
            }
            visited[ch] = 1;
            if (ch == ' ') {
                printf("' ' (space): %d\n", count);
            } else {
                printf("'%c': %d\n", ch, count);
            }
        }
    }

    return 0;
}
# Output:
<img width="210" height="118" alt="image" src="https://github.com/user-attachments/assets/1f53c172-aca8-44c2-901e-c84980694e4e" />

# Result: 
Thus, the program was implemented and executed successfully, and the required output was obtained.


# 19AI304-Fundamentals-of-C-Programming-2025-Odd-M3
# IAPR-3- Module 3 - FoC
# Ex.No:15
  Formulate a C program to remove duplicate words from a given string and display the string with only unique words.
# Date : 
# Aim:
  To formulate a C program to remove duplicate words from a given string and display the string with only unique words.
# Algorithm:
### Step 1:
  Start
### Step 2: 
  Include the standard input-output library: #include<stdio.h>.
### Step 3: 
  Declare a character array `str` to store the input string and a 2D array `words` to store individual words.
### Step 4: 
  Read the input string using `scanf("%[^\n]s", str);`
### Step 5: 
 Split the string into words:
 - Traverse the string character by character.  
 - When a space is encountered, terminate the current word with `'\0'` and move to the next row in `words`.  
 - Otherwise, copy the character into the current word.
### Step 6: 
  Compare each word with all other words to detect duplicates:
  - If a duplicate is found, mark it by setting the first character to `'\0'`.
### Step 7: 
  Print all words that are not marked as duplicates.
### Step 8: 
  Stop
# Program:
#include <stdio.h>
#include <string.h>

#define MAX_WORDS 100
#define MAX_LEN 100

int main() {
    char str[MAX_WORDS * MAX_LEN];
    char words[MAX_WORDS][MAX_LEN];
    int wordCount = 0;
    int i = 0, j = 0, k;

    printf("Enter a string: ");
    scanf(" %[^\n]", str);

    // Step 5: Split the string into words
    while (str[i] != '\0') {
        if (str[i] == ' ' || str[i] == '\t') {
            if (j > 0) {
                words[wordCount][j] = '\0';
                wordCount++;
                j = 0;
            }
        } else if (wordCount < MAX_WORDS && j < MAX_LEN - 1) {
            words[wordCount][j] = str[i];
            j++;
        }
        i++;
    }

    if (j > 0 && wordCount < MAX_WORDS) {
        words[wordCount][j] = '\0';
        wordCount++;
    }

    // Step 6: Compare each word with other words and mark duplicates
    for (i = 0; i < wordCount; i++) {
        if (words[i][0] == '\0') {
            continue;
        }
        for (j = i + 1; j < wordCount; j++) {
            if (words[j][0] != '\0' && strcmp(words[i], words[j]) == 0) {
                words[j][0] = '\0';
            }
        }
    }

    // Step 7: Print all non-duplicate words
    printf("Unique words: ");
    int first = 1;
    for (k = 0; k < wordCount; k++) {
        if (words[k][0] != '\0') {
            if (!first) {
                printf(" ");
            }
            printf("%s", words[k]);
            first = 0;
        }
    }
    printf("\n");

    return 0;
}
# Output:
<img width="342" height="135" alt="image" src="https://github.com/user-attachments/assets/1471213d-41e7-4eda-90c0-e8c8a99bbe40" />

# Result: 
Thus, the program was implemented and executed successfully, and the required output was obtained.

