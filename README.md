# C---assignment-for-attendance-on-27.05.2026

## Execute the following programs and create a  document in github with question, code and output and then upload the pdf file generated from github and also give the github link in the submission.

### 1. Write a program to read a string and count the number of vowels using a separate function.

PROGRAM:
```
#include <stdio.h>
int countVowels(char str[]) {
    int i = 0, count = 0;

    while(str[i] != '\0') {
        char ch = str[i];

        if(ch == 'a' || ch == 'e' || ch == 'i' || ch == 'o' || ch == 'u' ||
           ch == 'A' || ch == 'E' || ch == 'I' || ch == 'O' || ch == 'U') {
            count++;
        }
        i++;
    }
    return count;
}

int main() {
    char str[100];
    printf("Enter a string: ");
    fgets(str, sizeof(str), stdin);
    printf("Number of vowels = %d", countVowels(str));
    return 0;
}
```

OUTPUT:

<img width="1202" height="761" alt="image" src="https://github.com/user-attachments/assets/a6b442f4-49b0-43bd-b97c-e464504f7551" />


### 2. Write a function to reverse a string without using library functions like strrev().

PROGRAM:
```
#include <stdio.h>
void reverseString(char str[]) {
    int i, length = 0;
    char temp;
    while(str[length] != '\0') {
        length++;
    }
    length--; 
    for(i = 0; i < length / 2; i++) {
        temp = str[i];
        str[i] = str[length - i - 1];
        str[length - i - 1] = temp;
    }
}
int main() {
    char str[100];
    printf("Enter a string: ");
    scanf("%s", str);
    reverseString(str);
    printf("Reversed string = %s", str);
    return 0;
}
```

OUTPUT:

<img width="1205" height="681" alt="image" src="https://github.com/user-attachments/assets/be92924d-5c69-40d6-bdfb-3e2a3a697925" />


### 3. Write a program to check whether a given string is palindrome or not using functions.

PROGRAM:
```
#include <stdio.h>
int isPalindrome(char str[]) {
    int i, length = 0;
    while(str[length] != '\0') {
        length++;
    }
    for(i = 0; i < length / 2; i++) {
        if(str[i] != str[length - i - 1]) {
            return 0;
        }
    }
    return 1;
}
int main() 
{
    char str[100];
    printf("Enter a string: ");
    scanf("%s", str);
    if(isPalindrome(str))
        printf("Palindrome");
    else
        printf("Not a palindrome");
    return 0;
}
```

OUTPUT:

<img width="1186" height="736" alt="image" src="https://github.com/user-attachments/assets/ec67e4fe-8797-4b25-a6af-405a61cda82f" />



### 4. Write a function to calculate the length of a string manually.

PROGRAM:
```
#include <stdio.h>
int stringLength(char str[]) {
    int count = 0;
    while(str[count] != '\0') {
        count++;
    }
    return count;
}
int main() 
{
    char str[100];
    printf("Enter a string: ");
    scanf("%s", str);
    printf("Length of string = %d", stringLength(str));
    return 0;
}
```

OUTPUT:

<img width="1208" height="506" alt="image" src="https://github.com/user-attachments/assets/7983142b-3b65-4f1f-a934-d5493d8a165b" />

### 5. Write a function to count the number of words in a sentence.

PROGRAM:
```
#include <stdio.h>
int countWords(char str[]) {
    int i = 0, words = 1;
    while(str[i] != '\0') {
        if(str[i] == ' ' && str[i + 1] != ' ') {
            words++;
        }
        i++;
    }
    return words;
}
int main() 
{
    char str[200];
    printf("Enter a sentence: ");
    fgets(str, sizeof(str), stdin);
    printf("Number of words = %d", countWords(str));
    return 0;
}
```

OUTPUT:

<img width="1324" height="587" alt="image" src="https://github.com/user-attachments/assets/dd844cbd-c4ca-4ee9-be8b-bce6c9795e5c" />
