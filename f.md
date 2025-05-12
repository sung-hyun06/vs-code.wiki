# 0407
```c
#include<stdio.h>
int TotalInteger(int start, int end);
int main()
{
    int sum=0;

    sum=TotalInteger(1, 50);
    printf("total : %d\n", sum);
}
int TotalInteger(int start, int end)
{
    int sum=0;
    for(int i=start; i<=end; i++)
      sum=sum+i;
    
    return sum;
}

#include<stdio.h>
void PrintTotalInteger()
{
    int sum=0;
    for(int i=1; i<=100; i++)
      sum=sum+i;
    
    printf("sum=%d\n", sum);
}
int main()
{
    PrintTotalInteger
}

#include<stdio.h>
void PrintEven(int start, int end, int isOdd)
{
    for(int i=start; i<end; ++i)
    {
        if(i%2==isOdd)
        {
            printf("%d ", i);
        }
    }
    printf("\n");
}
int main()
{
    PrintEven(1, 100, 1);
    PrintEven(300, 200, 0);
}

#include<stdio.h>
void PrintEven()
{
    for(int i=1; i<100; i++)
    {
        if(i%2==0)
        {
            printf("%d ", i);
        }
    }
    printf("\n");
}
int main()
{
    PrintEven();
    PrintEven();
    PrintEven();
}

#include<stdio.h>
void PrintAdd(int lhs, int rhs)
{
    int sum=lhs+rhs;
    return sum;
}
int main()
{
    int a=10;
    int b=20;
    int result=0;

    result=Add(a, b);
    printf("sum = %d\n", result);
    printf("sum = %d\n", Add(10, 50));
    printf("sum = %d\n", Add(4, 5));
}

#include<stdio.h>
void PrintHello(int size)
{
    for(int i=0; i<size; ++i)
        printf("Hello : %d\n", i+1);
    printf("\n");
}
int main()
{
    PrintHello(2);
    PrintHello(5);
    PrintHello(10);
}

#include<stdio.h>
void PrintHello()
{
    printf("Hello\n");
    printf("Hello\n");
    printf("Hello\n");
}
int main()
{
    PrintHello();
    PrintHello();
}

#include<stdio.h>
int main()
{
    puts("Hello\n");
    return 0;
}

#include<stdio.h>
int main()
{
    printf("Hello\n");
    printf("int : %d\n", 100);
    printf("string : %s\n", "Hello");
    return 0:
}

#include<stdio.h>
int main()
{
    printf("Hello\n");
    printf("int : %d\n", 100);
    printf("string : %s\n", "Hello");
}
```