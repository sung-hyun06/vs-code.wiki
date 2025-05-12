# 0512
```c
//ASCII[1B](문자 encoding)<->Limcode
//ASCII는 문자코드를 가지지 않음(영어만 표현)
//대부분의 언어들은 UTF-16이다

// #include<stdio.h>
// int main()
// {
//     char c=10;
//     double d=4.5;
//     char* p1=&c;
//     double* p2=&d;

//     //메모리 주소 4개(변수 개수=메모리 개수)
// }

// #include<stdio.h>
// int main()
// {
//     int n=10;
//     int* p=&n;

//     *p=20; //n값 20으로 바꾸기


// }

// #include<stdio.h>
// int main()
// {
//     char arr[2]={1, 2}; //pc[0], pc[1]
//     double arr[3]={1.1, 2.2, 3.3}; //pd[0], pd[1], pd[2]
//     char* pc=&arr[0];
//     double* pd=&darr[0];
//     //변수 개수 7개(arr[2]+arr[3]+pc+pd)


// }

// #include<stdio.h>
// int main()
// {
//     int n=65;
//     printf("%d\n", 65);
//     printf("%d\n", n);

// }

// #include<stdio.h>
// int main()
// {
//     int n=65;
//     printf("%d %c\n", 65, 65);
//     printf("%d %c\n", n, n);
//     //모든 데이터터는 정수이다

// }

// #include<stdio.h>
// int main()
// {
//     int n=65;
//     printf("%d %c\n", n, n);
//     printf("%d %c\n", n+1, n+1);

// }

// #include<stdio.h>
// int main()
// {
//     int n1=65;
//     int n2='A';

//     printf("%d %d\n", n1, n2);
//     printf("%c %c\n", n1, n2);

// }

// #include<stdio.h>
// int main()
// {
//     for(int i='A'; i<='Z'; ++i)
//     printf("%d : %c\n", i, i);

// }

// #include<stdio.h>
// int main()
// {
//     printf("%c %s\n", 'A', "A");
//     //'A'문자(길이가 존재) | "A"문자열(길이가 존재하지 않음)
//     //문자열 표현(메모리) | 1. 길이+문자열 2. 문자열+끝표식('\A'[널문자])
//     //"A"=2B, "ABC"=4B, "Hello"=6B (마지막에 널문자 때문에 하나씩 더 추가)
//     //C언어를 문자열 데이터로 저장하는 방법 1. 포인터(char* s) 2. 배열(char arr[4]) (둘 다 char형만 사용) / 1B

// }

// #include<stdio.h>
// int main()
// {
//     char* s="ABC";
//     char arr[4]="ABC";

//     printf("%s %s\n", s, &arr[0]);
//     printf("%s %s\n", s+1, &arr[0]+1);

// }

// #include<stdio.h>
// int main()
// {
//     char* s="ABC";
//  //상수 문자열은 주소로 취급("ABC")
//     printf("%s %s\n", s, "ABC"); //ABC ABC
//     printf("%s %s\n", s+1, "ABC"+ 1); //BC BC
//     printf("%c %c\n", s[0], "ABC"[0]); //A A
//     printf("%c %c\n", s[1], "ABC"[1]); //B B

// }

// #include<stdio.h>
// int main()
// {
//     char* s=NULL;
//     s="ABC";

//     printf("%p %s\n", s, s);
//     printf("%p %s\n", s+1, s+1);

// }

// #include<stdio.h>
// int main()
// {
//     char* s=NULL;
//     s="ABC";

//     char* s2=s+1;

//     printf("%s %s\n", s, s2); //ABC BC

// }

// #include<stdio.h>
// int main()
// {
//     printf("%s\n", "Hello");
//     char* s="Hello";
//     for(int i=0; i<5; ++i) //i<5==s[i]!='\0'
//         printf("%c\n", s[i]);

// }

// #include<stdio.h>
// int main()
// {
//     printf("%s\n", "Hello");
//     char* s="Hello";
//     for(int i=0; s[i]!='\0'; ++i)     
//         printf("%c : %d\n", s[i], s[i]);

// }

// #include<stdio.h>
// void PrintStringToAscii(char* s)
// {
//     for(int i=0; s[i]!='\0'; ++i)     
//          printf("%c : %d\n", s[i], s[i]);
//     printf("\n");
// }
// int main()
// {
//     printf("%s\n", "Hello");
//     PrintStringToAscii("Hello");

// }

// #include<stdio.h>
// void PrintStringToAscii(char* s)
// {
//     for(int i=0; s[i]!='\0'; ++i)     
//          printf("%c : %d\n", s[i], s[i]);
//     printf("\n");
// }
// int main()
// {
//     PrintStringToAscii("Hello!");
//     PrintStringToAscii("abc");
//     PrintStringToAscii("12345678\n");

// }
```