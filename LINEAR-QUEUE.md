include<stdio.h>

#include<stdlib.h>

#define SIZE 30

struct queue

{

int front,rear;

int items[SIZE];

};
void createqueue(struct queue*Q)



{

Q->front=0;


Q->rear=-1;

}
int isEmpty(struct queue*Q)



{
if(Q->front>Q->rear)



    return 1;

return 0;
}
int isFull(struct queue *Q)

{
if(Q->rear==(SIZE-1))

    return 1;

return 0;

}
void insert(struct queue*Q,int x)

{
if(isFull(Q))

    printf("Queue is full\n");

else
{
    Q->rear++;

    Q->items[Q->rear]=x;

}

}
int dlt(struct queue *Q)

{

int x;

    x=Q->items[Q->front];

    Q->front++;

    return x;
}
void display(struct queue*Q)

{

 FILE *fp4 = fopen("queue.txt", "w");

int i;

for(i=Q->front;i<=Q->rear;i++)

    {

        printf("%d ",Q->items[i]);

        fprintf(fp4, "%d ", Q->items[i]);

    }

} int main()

{

struct queue Q;

int x,n,ch;

FILE* fp2 = fopen("insert.txt", "w");

FILE* fp3 = fopen("dlt.txt", "w");

createqueue(&Q);

while(1)
{
     printf("enter the choice\n");

     printf("\n1.Insert\n");

    printf("2.Delete\n");

    printf("3.Display\n");

    printf("4.Exit\n");

    scanf("%d",&ch);

    switch(ch)
    {
         case 1: printf("Enter element:");

                 scanf("%d",&x);

                 fprintf(fp2, "%d ", x);

                 insert(&Q,x);

                 break;

         case 2:if(isEmpty(&Q))

              printf("queue empty\n");

              else

               {

                n=dlt(&Q);

                fprintf(fp3, "%d ", n);

               // printf("%d\n",n);

              }
               break;

        case 3:display(&Q);

               break;

        case 4:exit(0);


    }

}

}