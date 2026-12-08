### EXP NO 26: C PROGRAM TO DISPLAY STACK ELEMENTS USING LINKED LIST.

### AIM:

To write a C program to display stack elements using linked list.

### ALGORITHM:

1.	Define a structure Node with two members: data to store the integer value and next to point to the next node in the linked list.

2.	Declare a global variable head representing the starting node of the linked list.

3.	Define a function display to print the elements of the linked list.

4.	Declare a pointer p and initialize it with the head of the linked list.

5.	Use a while loop to traverse the linked list:

6.	Print the data of the current node.

7.	Move to the next node using the next pointer.

### PROGRAM:

```
struct Node   
{  
float data;  
struct Node *next;  
}*head;  
void display()  
{  
    struct Node *ptr = head;
    while(ptr!=NULL)  
    {  
        printf("%.3f\n",ptr->data);  
        ptr=ptr->next;  
    }  
}
```

### OUTPUT:

<img width="387" height="398" alt="image" src="https://github.com/user-attachments/assets/3029dde4-4956-4925-ac45-9421dd4525bb" />

### RESULT:

Thus, the program to display stack elements using linked list is verified successfully. 


### EXP.NO 27: C PROGRAM TO POP AN ELEMENT FROM THE GIVEN STACK USING LINKED LIST.

### AIM:

To write a C program to pop an element from the given stack using liked list.

### ALGORITHM:

1.	Check for Empty Stack

2.	If head is equal to NULL, Print "Stack is empty."

3.	Else Proceed to the next step.

4.	Set head to point to the next node in the stack.
 
### PROGRAM:

```
struct Node   
{  
float data;  
struct Node *next;  
}*head;  
void pop()  
{
    struct Node *ptr= head;
    if(head==NULL){
        printf("stack is empty");
    }
    else{
        head=head->next;
        free(ptr);
    }
}
```

### OUTPUT:

<img width="1022" height="525" alt="image" src="https://github.com/user-attachments/assets/53bb0bfa-71bb-47b2-8ffe-cd3b0af1ef0b" />

### RESULT:

Thus, the program to pop an element from the given stack using liked list is verified successfully.

 
### EXP NO:28 C PROGRAM TO DISPLAY QUEUE ELEMENTS USING LINKED LIST.

### AIM:

To write a C program to display queue elements using linked list.

### ALGORITHM:

1.	Check if Queue is Empty

2.	Display Queue Elements

3.	Print the data of the current node pointed to by front

4.	Update front to point to the next node.

5.	End the display function.
 
### PROGRAM:

```
struct Node
{
   int data;
   struct Node *next;
}*front=NULL,*rear=NULL;
void display()
{
    struct Node *ptr= front;
    if(front==NULL)
    {
        printf("queue is empty");
    }
 
    while (ptr!=NULL)
    {
        printf("%d\n",ptr->data);
        ptr=ptr->next;
    }
}
```

### OUTPUT:

<img width="496" height="445" alt="image" src="https://github.com/user-attachments/assets/59135be1-2b39-4c88-9a88-076461f9564f" />

### RESULT:

Thus, the program to display queue elements using linked list is verified successfully.


### EXP NO:29 C PROGRAM TO INSERT ELEMENTS IN QUEUE USING LINKED LIST

### AIM:

To write a C program to insert elements in queue using linked list

### ALGORITHM:

1.	Allocate Memory for New Node

2.	Set Data and Next Pointer

3.	Check if Queue is Empty

4.	Set both front and rear to point to the new node p.

5.	Set the next pointer of the current rear to point to the new node p.

6.	End of Enqueue Operation
 
### PROGRAM:

```
struct Node
{
   int data;
   struct Node *next;
}*front=NULL,*rear=NULL;
void enqueue(int data)
{
    struct Node *ptr=(struct Node *)malloc (sizeof(struct Node));
    ptr->data=data;
    struct Node *p=front;
    if(front==NULL)
    {
        front=rear=ptr;
    }
    else
    {
        while(p->next!=NULL)
        {
            p=p->next;
        }
        p->next=ptr;
        ptr->next=NULL;
    }
}
```

### OUTPUT:

<img width="518" height="445" alt="image" src="https://github.com/user-attachments/assets/3b9d6471-b79f-4e79-b80f-a3fc2324b48c" />

### RESULT:

Thus, the program to insert elements in queue using linked list is verified successfully.


### EXP NO:30 C FUNCTION TO FIND THE PEEK OF QUEUE USING LINKED LIST.


### AIM:

The aim of this function is to retrieve the "peek" (the front element) of a queue implemented using a linked list

### ALGORITHM:

1.	Check if the queue is empty:
o	If the queue is empty (i.e., the front pointer is NULL), return an error or a message indicating that the queue is empty.

2.	Access the front element:
o	If the queue is not empty, return the data stored in the front node of the linked list (i.e., the element at the head of the queue).

### PROGRAM:

```
struct Node
{
   float data;
   struct Node *next;
}*front=NULL,*rear=NULL;
void peek()
{
    printf("%.2f",front->data);
}
```

### OUTPUT:

<img width="397" height="466" alt="image" src="https://github.com/user-attachments/assets/137f33cf-4f1a-4e47-984d-4c9141d1a299" />


### RESULT:

Thus, the program to retrieve the "peek" (the front element) of a queue implemented using a linked list is verified successfully.


