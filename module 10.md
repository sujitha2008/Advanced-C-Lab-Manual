### EXP NO:16 C PROGRAM TO SEARCH A GIVEN ELEMENT IN THE GIVEN LINKED LIST.

### AIM:

To write a C program to search a given element in the given linked list.

### AlGORITHM:

1.	Define the structure for a node in a linked list.

2.	Define the search function to find a specific character in the linked list.

3.	Initialize the head of the linked list as needed.

4.	Call the search function and perform other linked list operations as needed.

 
### PROGRAM:

```

struct Node {
    float data;
    struct Node* next;
};

struct Node* head = NULL;

void search(float item) {
    struct Node* temp = head;
    int pos = 1;
    while (temp != NULL) {
        if (temp->data == item) {
            printf("item %.2f found at location %d\n", item, pos);
            return;
        }
        temp = temp->next;
        pos++;
    }
    printf("Item not found\n");
}
```

### OUTPUT:

<img width="637" height="317" alt="image" src="https://github.com/user-attachments/assets/0f79ed70-0724-494d-b865-7378d03db68e" />


### RESULT:
Thus, the program to search a given element in the given linked list is verified successfully.

 
### EXP NO:17  PROGRAM TO INSERT A NODE IN A LINKED LIST.

### AIM:

To write a C program to insert a node in a linked list.

### ALGORITHM:

1.	Define the structure for a node in a linked list

2.	Define the insert function to insert a new node with character data at the end of the linked list.

3.	Initialize the head of the linked list as needed.

4.	Call the insert function and perform other linked list operations as needed.
 
### PROGRAM:

```

struct Node{
    float data; 
    struct Node *next;
}*head;
void insert(float data)
{
    struct Node *ptr=(struct Node *)malloc(sizeof(struct Node));
    ptr->data=data;
    struct Node *p=head;
    if(p==NULL)
    {
        head=ptr;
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

<img width="507" height="365" alt="image" src="https://github.com/user-attachments/assets/e1bb65b0-dca0-4589-9697-9f5d10852b19" />

### RESULT:

Thus, the program to insert a node in a linked list is verified successfully.
 

### EXP NO:18 C PROGRAM TO TRAVERSE A DOUBLY LINKED LIST

### AIM:

To write a C program to traverse a doubly linked list.

### ALGORITHM:

1.	Initialize a temporary pointer (temp) to the head of the list.

2.	Use a while loop to traverse the list until the end (temp == NULL) is reached.

3.	Inside the loop, print the data of the current node.

4.	Move to the next node by updating the temp pointer to point to the next node (temp = temp->next).
 
### PROGRAM:

```
struct Node
{
    struct Node *prev;
    struct Node *next;
    char data;
}*head;
void display()
{
    struct Node *ptr;
    ptr=head;
    while(ptr!=NULL)
    {
        printf("%c\n",ptr->data);
        ptr=ptr->next;
    }
}
```

### OUTPUT:

<img width="283" height="318" alt="image" src="https://github.com/user-attachments/assets/e659fe54-0692-48f1-85ea-5789338c988b" />

### RESULT:

Thus, the program to traverse a doubly linked list is verified successfully. 


### EXP NO:19 C PROGRAM TO INSERT AN ELEMENT IN DOUBLY LINKED LIST

### AIM:

To write a C program to insert an element in doubly linked list

### ALGORITHM:

1.	Create a new node (newNode) and allocate memory for it.

2.	Set the data of the new node to the provided value.

3.	If the list is empty, set the new node as the head.

4.	If the list is not empty, traverse the list to find the last node.

5.	Set the new node's prev pointer to the last node and update the last node's next pointer to the new node.
 
### PROGRAM:

```
struct Node
{
    struct Node *prev;
    struct Node *next;
    float data;
}*head;

void insert(float data)
{
 struct Node *ptr= (struct Node *)malloc(sizeof(struct Node));
 ptr->data=data;
 struct Node *p=head;
 if(p==NULL){
     head=ptr;
 }
 else{
     while(p->next!=NULL){
         p=p->next;
     }
     p->next=ptr;
     ptr->prev=p;
     ptr->next=NULL;
 }
}
```

### OUTPUT:

<img width="500" height="342" alt="image" src="https://github.com/user-attachments/assets/a3ada9f5-4bc2-4e29-b178-bb4f3757d06f" />

### RESULT:
Thus, the program to insert an element in doubly linked list is verified successfully.


### EXP NO:20 C FUNCTION TO DELETE A GIVEN ELEMENT IN THE GIVEN LINKED LIST

### AIM:

To write a C function that deletes a given element from a linked list.

### ALGORITHM:

1.	Check if the Linked List is Empty:
o	If the head of the linked list is NULL, print a message indicating the list is empty and exit the function.

2.	Traverse the Linked List:
o	Start from the head node and iterate through the list to find the node that contains the given element (data).

3.	Handle Deletion of the First Node:
o	If the element to be deleted is found in the head node:
	Update the head of the linked list to point to the next node (i.e., head = head->next).
	Free the memory allocated to the node to be deleted.
	Exit the function.

4.	Traverse and Delete from the Middle or End:
o	If the element is not in the head node, continue traversing the list by checking each node’s next pointer.
o	When the node with the element is found, update the previous node’s next pointer to point to the next node of the node to be deleted (prev->next = current->next).
o	Free the memory allocated to the node to be deleted.

5.	Handle the Case when the Element is Not Found:
o	If the element is not found in any node, print a message indicating the element is not present in the list.

6.	End the Function.


### PROGRAM:

```
struct Node{
    float data; 
    struct Node *next;
}*head;
void delete()
{
struct Node *ptr;
ptr=head;
if(ptr==NULL){
printf("List is empty\n");
} else{
    ptr=head;
    head=ptr->next;
    free(ptr);
    printf("Node deleted from the begining ...\n");
}   
    
}
```

### OUTPUT:

<img width="1002" height="475" alt="image" src="https://github.com/user-attachments/assets/f49f2fd8-008f-4347-bc02-bc62a198bbce" />

### RESULT:

Thus, the function that deletes a given element from a linked list is verified successfully.





