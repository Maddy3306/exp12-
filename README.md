
Program:

//type your code here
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

//paste your output here
<img width="406" height="463" alt="Screenshot 2026-11-29 090749" src="https://github.com/user-attachments/assets/c0803438-1ae9-438b-9f40-09ce97c1f62f" />



Result:
@@ -40,11 +57,29 @@ Algorithm:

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
<img width="1007" height="562" alt="Screenshot 2026-11-29 090848" src="https://github.com/user-attachments/assets/b4b7e320-b778-4ed7-9932-ffe054d7a070" />



@@ -64,11 +99,37 @@ Algorithm:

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
<img width="535" height="510" alt="Screenshot 2026-11-29 090949" src="https://github.com/user-attachments/assets/d424e3ec-7499-4965-aa46-dc59d5cba1a7" />


Result:
Thus, the program to display queue elements using linked list is verified successfully.
@@ -90,11 +151,35 @@ Algorithm:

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
<img width="535" height="516" alt="Screenshot 2026-11-29 091042" src="https://github.com/user-attachments/assets/93b5b2de-fad1-49f4-9bc2-1886a9e8673c" />


Result:
Thus, the program to insert elements in queue using linked list is verified successfully.
@@ -117,16 +202,34 @@ o	If the queue is not empty, return the data stored in the front node of the lin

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

<img width="423" height="540" alt="Screenshot 2026-11-29 091130" src="https://github.com/user-attachments/assets/2af9a519-3053-4cf3-9441-4214d4ec56b2" />



Result:

Thus, the program to retrieve the "peek" (the front element) of a queue implemented using a linked list is verified successfully.






