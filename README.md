7.	Move to the next node using the next pointer.

Program:
```
struct Node   
{  
float data;  
struct Node *next;  
}*head;  
void display()  
{ 
    struct Node *current=head;
    while(current!=NULL)
    {
        printf("%.2f\n",current->data);
        current=current->next;
    }
}
```
Output:

//type your code here

Output:
<img width="271" height="295" alt="image" src="https://github.com/user-attachments/assets/3d5837fb-1401-4f4e-ba53-3228c7aa5c85" />

//paste your output here


Result:
@@ -40,11 +55,30 @@ Algorithm:

Program:

//type your code here
```
struct Node   
{  
float data;  
struct Node *next;  
}*head;  
void pop()  
{ 
    if(head!=0)
    {
        head=head->next;
    }
    else
    {
        printf("stack is empty");
    }
}

```

Output:

//paste your output here
<img width="632" height="357" alt="image" src="https://github.com/user-attachments/assets/d8bc817f-8b8a-4404-a100-33b3ba9828d0" />




@@ -64,11 +98,36 @@ Algorithm:

Program:

//type your code here
```
struct Node
{
   int data;
   struct Node *next;
}*front=NULL,*rear=NULL;
void display()
{
 struct Node *current=front;
 if(current==NULL)
 {
     printf("queue is empty");
 }
 else
 {
 printf("queue elements:\n");
 while(current!=NULL)
{
    
   printf("%c\n",current->data);
   current=current->next;
}
}
}
```

Output:

//paste your output here
<img width="336" height="323" alt="image" src="https://github.com/user-attachments/assets/07d06b2b-3674-44a2-94c2-21f3ce554d24" />


Result:
Thus, the program to display queue elements using linked list is verified successfully.
@@ -90,11 +149,36 @@ Algorithm:

Program:

//type your code here
```
struct Node
{
   int data;
   struct Node *next;
}*front=NULL,*rear=NULL;
void enqueue(int data)
{
    struct Node *current = (struct Node*)malloc(sizeof(struct Node));
    current->data = data;
    current->next = NULL;

    if (front == NULL)
    {
        front = rear = current;
    }
    else
    {
        rear->next = current;
        rear = current;
    }
}
```

Output:

//paste your output here

<img width="342" height="327" alt="image" src="https://github.com/user-attachments/assets/7b5e7c0d-f29b-4b08-896a-e5c6c69c6ed0" />



Result:
Thus, the program to insert elements in queue using linked list is verified successfully.
@@ -117,11 +201,32 @@ o	If the queue is not empty, return the data stored in the front node of the lin

Program:

//type your code here

```

struct Node
{
   float data;
   struct Node *next;
}*front=NULL,*rear=NULL;
void peek()
{
    if(front==NULL)
    {
        printf("queue is empty");
    }
    else
    {
        printf("%.2f",front->data);
    }
}

```
Output:

//paste your output here


<img width="272" height="340" alt="image" src="https://github.com/user-attachments/assets/821510a2-a8fd-4d03-945a-fd0f5a44fa6c" />



