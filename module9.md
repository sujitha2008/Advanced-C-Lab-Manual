### EXP NO:11 C PROGRAM TO DISPLAY STACK ELEMENTS USING AN ARRAY.

### AIM:

To write a C program to display stack elements using an array.

### ALGORITHM:

1.	Include Necessary Header Files

2.	Declare Global Variables

3.	Define the Display Function

4.	Main Function (or Other Relevant Code)

5.	Initialize the stack and top as needed.

6.	Perform stack operations (push, pop, etc.).

7.	Use the display function to visualize the stack's contents
 
### PROGRAM:

```
float stack [100];
int top,i;
void display()
{
    for(i=top;i>=0;i--)
    {
        printf("%.1f ",stack[i]);
    }
}
```

### OUTPUT:

<img width="542" height="450" alt="image" src="https://github.com/user-attachments/assets/0a9f51ab-0008-424d-a893-6bb6b551d9bf" />

### RESULT:

Thus, the program to display stack elements using an array is verified successfully.
 

### EXP NO:12  PROGRAM TO PUSH THE GIVEN ELEMENT IN TO A STACK USING ARRAY.

### AIM:

To create a C program to push the given element in to a stack using array.

### ALGORITHM:

1.	Declare global variables for the stack size, top index, and the stack itself.

2.	Define the push function to add a floating-point number to the stack.

3.	Initialize the stack size, top index, and the stack itself.

4.	Call the push function as needed.
 
### PROGRAM:

```
float stack[100];
int size=3,top=-1,i;
void push (float data)
{
    if(top==size-1)
    {
        printf("stack is full\n");
    }
    else
    {
        top+=1;
        stack[top]=data;
    }
}
```

### OUTPUT:

<img width="613" height="448" alt="image" src="https://github.com/user-attachments/assets/e31a45b3-a95a-4d2c-8e76-81995e7d5b4b" />

### RESULT:

Thus, the program to push the given element in to a stack using array is verified successfully

 
### EXP NO:13 C PROGRAM TO DISPLAY QUEUE ELEMENTS USING ARRAY.

### AIM:

To write a C program to display queue elements using array

### ALGORITHM:

1.	Declare global variables for the queue, rear, front, and iteration.

2.	Define the display function to print the elements of the queue.

3.	Initialize the queue, rear, and front as needed.

4.	Call the display function and perform other queue operations as needed.
 
### PROGRAM:

```
int front,rear;
int queue[50];
void display()
{
    if(front==-1||front>rear)
    {
        printf("No elements to display");
    }
    else
    {
        for(int i=front;i<=rear;i++)
        {
            printf("%d\n",queue[i]);
        }
    }
}
```

### OUTPUT:

<img width="638" height="445" alt="image" src="https://github.com/user-attachments/assets/07c6c4a7-d66a-468d-9c7f-5dbac3cbd772" />

### RESULT:

Thus, the program to display queue elements using array is verified successfully.


### EXP NO:14 C PROGRAM TO INSERT ELEMENTS IN QUEUE USING ARRAY.

### AIM:

To write a C program to insert elements in queue using array.

### ALGORITHM:

1.	Declare global variables for the size, rear, front, and the queue itself.

2.	Define the enqueue function to add a float to the queue.

3.	Initialize the rear, front, and size of the queue as needed.

4.	Call the enqueue function as needed.

### PROGRAM:

```
float queue[50];
int front=-1,rear=-1;
void enqueue(float data)
{
    if(front==-1||rear==-1)
    {
        front=0;
        rear=0;
        queue[rear]=data;
    }
    else
    {
     rear+=1;
     queue[rear]=data;
    }
}
```

### OUTPUT:

<img width="686" height="371" alt="image" src="https://github.com/user-attachments/assets/1a0eec58-02f9-47f7-804b-978c76873be7" />

### RESULT:

Thus, the program to insert elements in queue using array is verified successfully.


### EXP NO:15 C FUNCTION TO DELETE ELEMENTS IN QUEUE USING ARRAY

### AIM:

To create a function in C that deletes an element from a queue implemented using an array.

### ALGORITHM:

1.	Check if the Queue is Empty
o	If the front pointer is -1, it means the queue is empty, and there are no elements to delete. Print a message indicating that the queue is empty.

2.	Delete the Front Element
o	If the queue is not empty, the element at the front index is deleted.
o	Increment the front pointer by 1 to remove the element and point to the next element in the queue.

3.	Check if the Queue Becomes Empty After Deletion:
o	After deletion, check if the front pointer has passed the rear pointer (front > rear). If this is true, reset both front and rear to -1, indicating that the queue is now empty.

4.	End the Function.
   
### PROGRAM:

```
int front,rear;
char queue[50];
void dequeue()
{
    if(front ==-1 || front>rear)
    {
        printf("No elements to display");
    }
    else
    {
        front+=1;
    }
}
```

### OUTPUT:

<img width="642" height="567" alt="image" src="https://github.com/user-attachments/assets/78548b22-9ffc-433f-b642-96fd816cbfd5" />

### RESULT:

Thus, the function that deletes an element from a queue implemented using an array is verified successfully.
