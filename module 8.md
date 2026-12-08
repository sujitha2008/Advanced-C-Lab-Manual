### EXP NO:6 C PROGRAM PRINT THE LOWERCASE ENGLISH WORD CORRESPONDING TO THE NUMBER

### AIM:

To write a C program print the lowercase English word corresponding to the number

### ALGORITHM:

1.	Start
- Initialize an integer variable n.
  
2.	Input Validation

3.	Switch Statement cases.
-	Case 5: Print "seventy one"
-	Case 6: Print "seventy two"
-	Case 13: Print "seventy three"
-	...
-	Case 13: Print "seventy nine"
-	Default: Print "Greater than 13"

4.	Exit the program.
 
### PROGRAM:

```
#include <stdio.h>
int main()
{
    int n;
    scanf("%d",&n);
    switch(n)
    {
        case 11:printf("eleven");break;
        case 12:printf("twelve");break;
        case 13:printf("thirteen");break;
        case 14:printf("fourteen");break;
        case 15:printf("fifteen");break;
        case 16:printf("sixteen");break;
        case 17:printf("seventeen");break;
        case 18:printf("eighteen");break;
        case 19:printf("nineteen");break;
        default:printf("Greater than 19");
        return 0;
    }
}
```

### OUTPUT:

<img width="445" height="172" alt="image" src="https://github.com/user-attachments/assets/3ee1c834-2582-4e70-b1cf-b3877ac842ed" />

### RESULT:

Thus, the program is verified successfully

 
### EXP NO:7 C PROGRAM TO PRINT TEN SPACE-SEPARATED INTEGERS IN A SINGLE  LINE DENOTING THE FREQUENCY OF EACH DIGIT FROM 0 TO 3 .

### AIM:

To write a C program to print ten space-separated integers in a single line denoting the frequency of each digit from 0 to 3.

### ALGORITHM:
1.	Start
2.	Declare char array a[50] outer loop for each digit from 0 to 3
3.	Initialize counter c to 0
4.	For each character in the string print count c for current digit, followed by a space
5.	Increment h to move to the next digit
6.	End
 
### PROGRAM:

```
#include <stdio.h>
int main()
{
    char s[1000];
    int count[10] = {0};
    scanf("%s",s);
    for(int i=0;s[i]!='\0';i++)
    {
        if(s[i]>='0'&&s[i]<='9')
        {
            count[s[i] - '0']++;
        }
    }
    for(int i=0;i<10;i++)
    {
        printf("%d ",count[i]);
    }
    return 0;
}
```

### OUTPUT:

<img width="652" height="125" alt="image" src="https://github.com/user-attachments/assets/dd842aec-f1e5-402f-b974-c265da7d7973" />


### RESULT:

Thus, the program is verified successfully


### EXP NO:8 C PROGRAM TO PRINT ALL OF ITS PERMUTATIONS IN STRICT LEXICOGRAPHICAL ORDER.

### AIM:

To write a C program to print all of its permutations in strict lexicographical order.

### ALGORITHM:

1.	Start

2.	Declare variables s (pointer to an array of strings) and n (number of strings)


3.	Memory Allocation
Dynamically allocate memory for s to store an array of strings

4.	Input
Read the number of strings n from the user Dynamically allocate memory for each string in s

5.	Permutation Generation Loop

6.	Memory Deallocation
Free the memory allocated for each string in s Free the memory allocated for s

7.	End
 
### PROGRAM:

```
#include <stdio.h>
#include <string.h>
int main()
{
    int n;
    char s[10][20], temp[20];

    scanf("%d", &n);

    for(int i = 0; i < n; i++)
        scanf("%s", s[i]);
    for(int i = 0; i < n; i++)
        for(int j = i + 1; j < n; j++)
            if(strcmp(s[i], s[j]) > 0)
            {
                strcpy(temp, s[i]);
                strcpy(s[i], s[j]);
                strcpy(s[j], temp);
            }

    do
    {
        for(int i = 0; i < n; i++)
            printf("%s ", s[i]);
        printf("\n");

        int i = n - 2;
        while(i >= 0 && strcmp(s[i], s[i + 1]) >= 0)
            i--;

        if(i < 0) break;

        int j = n - 1;
        while(strcmp(s[i], s[j]) >= 0)
            j--;

        strcpy(temp, s[i]);
        strcpy(s[i], s[j]);
        strcpy(s[j], temp);

        for(int l = i + 1, r = n - 1; l < r; l++, r--)
        {
            strcpy(temp, s[l]);
            strcpy(s[l], s[r]);
            strcpy(s[r], temp);
        }

    } while(1);

    return 0;
}
```

### OUTPUT:

<img width="326" height="285" alt="image" src="https://github.com/user-attachments/assets/a0532bef-d75a-4a44-8695-fd180dec9646" />

### RESULT:

Thus, the program is verified successfully

 
### EXP NO:9 C PROGRAM PRINT A PATTERN OF NUMBERS FROM 1 TO N AS SHOWN BELOW.

### AIM:

To write a C program to print a pattern of numbers from 1 to n as shown below.

### ALGORITHM:

1.	Start

2.	Declare integer variables n, i, j, min

3.	Read the value of n from the user

4.	Calculate the length of the side of the square matrix: len = n * 2 - 1

5.	Matrix Generation Loop

6.	Calculate min as the minimum distance to the borders

7.	End
 
### PROGRAM:

```
#include <stdio.h>
int main()
{
    int n;
    scanf("%d",&n);
    for(int i=0;i<2*n-1;i++)
    {
        for(int j=0;j<2*n-1;j++)
        {
            int a=i,b=j;
            if(a>2*n-2-i) a=2*n-2-i;
            if(b>2*n-2-j) b=2*n-2-j;
            int min = a < b ? a:b;
            printf("%d ",n-min);
        }
        printf("\n");
    }
    return 0;
}
```

### OUTPUT:

<img width="482" height="495" alt="image" src="https://github.com/user-attachments/assets/8a386dff-023b-40f0-bc87-0d27ff3cec5f" />

### RESULT:

Thus, the program is verified successfully


### EXP NO:10 C PROGRAM TO FIND A SQUARE  OF NUMBER USING FUNCTION WITHOUT ARGUMENTS WITH RETURN TYPE

### AIM:

To write a C program that calculates the square of a number using a function that does not take any arguments, but returns the square of the number.

### ALGORITHM:

1.	Start.

2.	Define a function square() with no parameters. This function will return an integer value.

3.	Inside the function:
o	Declare an integer variable to store the number.
o	Ask the user to input a number.
o	Calculate the square of the number (multiply the number by itself).
o	Return the squared value.

4.	In the main function:
o	Call the square() function and display the result.

5.	End.

### PROGRAM:

```
#include <stdio.h>
void square();
int main(){
    
    square();
    return 0;
}
void square(){
    int a;
    scanf("%d",&a);
    float ans = a*a;
    printf("The square of %d is : %.2f",a,ans);
}
```

### OUTPUT:

<img width="353" height="185" alt="image" src="https://github.com/user-attachments/assets/7ae2b720-e863-4131-ad10-309eae45b37f" />

### RESULT:

Thus, the program is verified successfully



























