
### EXP NO:21 C PROGRAM TO CREATE A FUNCTION TO FIND THE GREATEST NUMBER

### AIM:

To write a C program to create a function to find the greatest number

### ALGORITHM:

1.	Include the necessary header #include <stdio.h>.

2.	Use a series of if and else if statements to compare the values and return the maximum among them.

3.	Declare variables n1, n2, n3, n4, and greater to store user input and the result.

4.	Use scanf to take four integers as input.

5.	Call the max_of_four function with the input integers and store the result in the greater variable

### PROGRAM:

```
#include <stdio.h>
int max_of_four(int a,int b,int c,int d)
{
    int max=a;
    if(max>b)
       max=b;
    if(c>max)
       max=c;
    if(d>max)
       max=d;
    return max;
}
int main()
{
    int a,b,c,d;
    scanf("%d %d %d %d",&a,&b,&c,&d);
    printf("%d ",max_of_four(a,b,c,d));
    return 0;
}
```

### OUTPUT:

<img width="296" height="265" alt="image" src="https://github.com/user-attachments/assets/26d50a72-21f1-4d1a-9b7b-0978d61b45e2" />

### RESULT:

Thus, the program  that create a function to find the greatest number is verified successfully.


### EXP NO:22 C PROGRAM TO PRINT THE MAXIMUM VALUES FOR THE AND, OR AND  XOR COMPARISONS

### AIM:

To write a C program to print the maximum values for the AND, OR and XOR comparisons

### ALGORITHM:

1.	Define a function calculate_the_max that takes two integers n and k as parameters.

2.	Declare variables a, o, and x to store the maximum values for AND, OR, and XOR operations, respectively.

3.	Use nested loops to iterate through pairs of integers (i, j) from 1 to n.

4.	Within the loops, check conditions for AND, OR, and XOR operations and update the corresponding maximum values (a, o, x).

5.	Declare variables n and k to store user input.

6.	Use scanf to take two integers as input.

7.	Call the calculate_the_max function with input values.
 
### PROGRAM:

```
#include <stdio.h>
#include <string.h>
#include <math.h>
#include <stdlib.h>
void calculate_the_maximum(int n, int k) {
    int max_and = 0;
    int max_or = 0;
    int max_xor = 0;
    for (int i = 1; i <= n; i++) {
        for (int j = i + 1; j <= n; j++) {
            int current_and = i & j;
            if (current_and < k && current_and > max_and) {
                max_and = current_and;
            }
            int current_or = i | j;
            if (current_or < k && current_or > max_or) {
                max_or = current_or;
            }
            int current_xor = i ^ j;
            if (current_xor < k && current_xor > max_xor) {
                max_xor = current_xor;
            }
        }
    }
    printf("%d\n", max_and);
    printf("%d\n", max_or);
    printf("%d\n", max_xor);
}
int main() {
    int n, k;
    scanf("%d %d", &n, &k);
    calculate_the_maximum(n, k);
    return 0;
}
```

### OUTPUT:

<img width="233" height="247" alt="image" src="https://github.com/user-attachments/assets/96a290f8-5bc5-4b1c-a8b2-8bd7918e574a" />

### RESULT:
Thus, the program to print the maximum values for the AND, OR and XOR comparisons
is verified successfully.


### EXP NO:23 C PROGRAM TO WRITE THE LOGIC FOR THE REQUESTS

### AIM:

To write a C program to write the logic for the requests

### ALGORITHM:

1.	Declare variables noshel and noque to store the number of shelves and the number of queries, respectively.

2.	Use scanf to take two integers as input for the number of shelves and queries.

3.	Declare a 2D array shelarr to represent shelves and books, and an array nobookarr to store the number of books on each shelf.

4.	Declare variables k and c to keep track of the book index and the total number of books.

5.	Use a for loop to iterate over the queries.

### PROGRAM:

```
#include <stdio.h>
#include <stdlib.h>
int main()
{
    int n,q;
    scanf("%d%d",&n,&q);
    int *shelves[n];
    int count[n];
    for(int i=0;i<n;i++)
    {
        shelves[i]=NULL;
        count[i]=0;
    }
    while(q--)
    {
        int type,x,y;
        scanf("%d",&type);
        if(type==1)
        {
            scanf("%d%d",&x,&y);
            shelves[x]=realloc(shelves[x],(count[x]+1)*sizeof(int));
            shelves[x][count[x]]=y;
            count[x]++;
        }
        else if(type==2)
        {
            scanf("%d%d",&x,&y);
            printf("%d\n",shelves[x][y]);
        }
        else if(type==3)
        {
            scanf("%d",&x);
            printf("%d\n",count[x]);
        }
    }
    return 0;

}
```

### OUTPUT:

<img width="527" height="398" alt="image" src="https://github.com/user-attachments/assets/73b7b0e7-fd3e-414d-9407-40e1169f00f1" />

### RESULT:

Thus, the program to write the logic for the requests is verified successfully.


### EXP NO:24 C PROGRAM PRINT THE SUM OF THE INTEGERS IN THE ARRAY.

### AIM:

To write a C program print the sum of the integers in the array.

### ALGORITHM:

1.	Declare a variable n to store the number of integers.

2.	Use scanf to take an integer n as input.

3.	Declare an array a of size n to store the integers.

4.	Declare a variable sum and initialize it to zero.

5.	Use a for loop to iterate n times:

6.	Use scanf to input each integer and add it to the sum.

7.	Print the final sum using printf.


### PROGRAM:

```
#include <stdio.h>
#include <stdlib.h>
int main()
{
    int n,i,sum=0;
    scanf("%d",&n);
    int *arr=malloc(n*sizeof(int));
    for(i=0;i<n;i++)
    {
        scanf("%d",&arr[i]);
    }
    for(i=0;i<n;i++)
    {
        sum+=arr[i];
    }
    printf("%d ",sum);
    free(arr);
    return 0;
}
```

### OUTPUT:

<img width="410" height="175" alt="image" src="https://github.com/user-attachments/assets/36c9fd32-4012-4972-b741-0f952157afa7" />

### RESULT:

Thus, the program prints the sum of the integers in the array is verified successfully.


### EXP NO 25: C PROGRAM TO COUNT THE NUMBER OF WORDS IN A  SENTENCE

### AIM:

To write a C program that counts the number of words in a given sentence.

### ALGORITHM:

1.	Input the sentence: Take a sentence from the user.

2.	Initialize a counter variable: This will keep track of the number of words.

3.	Process each character of the sentence:
o	Iterate through the sentence, checking each character.
o	If a character is not a space, it may belong to a word. If it's the first non-space character after a space or at the start, increment the word count.

4.	Handle spaces and punctuation: Skip over spaces, punctuation marks, and consider each word as a sequence of characters separated by spaces.

5.	Display the result: After processing the sentence, output the total word count.


### PROGRAM:

```
#include<stdio.h>
#include<string.h>
int main()
{
     char str[100];
     fgets(str,sizeof(str),stdin);
     int len=sizeof(str);
     int count=1;
     for(int i=0;i<len-1;i++){
     if(str[i]==' ')
     count++;                         
     }
printf("Total number of words in the string is :%d",count);
return 0;
}
```

### OUTPUT:

<img width="557" height="208" alt="image" src="https://github.com/user-attachments/assets/2a9e265f-5eaf-4d6d-839c-5386d86ba426" />

### RESULT:

Thus, the program that counts the number of words in a given sentence is verified 
successfully.
