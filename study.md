# 기본적인 암기
## 기본단위
- 1B = 8bit
## ASCII
- A(65) | Z(90) ```32차이```
- a(97) | z(122) ```32차이```
- https://velog.velcdn.com/images%2Fexploit017%2Fpost%2F9eb5ba8c-326f-4ede-9706-7c0d260c6301%2Fimage.png
## 메모리
- char(8bit)

- short(16bit)

- int(32bit)

- long(32bit)

- float(32bit)

- double(64bit)

- long long(64bit)

- long double(80bit)

## %~~
- %d 정수
- %c 문자
- %s 문자열
- %f 실수
- %p 주소

## 논리연산자
- &&=and
- ||=or
- !=not

## 단항연산자
- a++(1씩 증가)
- a--(1씩 감소)

## 비교연산자
- a < b
- a > b
- a <= b
- a >= b
- a == b
- a != b

## 산술연산자
- a + b (합)
- a - b (차)
- a * b (곱)
- a / b (나눔)
- a % b (나머지)

# for
```c
 #include<stdio.h>
 int main()
 {
     printf("%s\n", "Hello");
     char* s="Hello";
     for(int i=0; i<5; ++i) //i<5==s[i]!='\0'
         printf("%c\n", s[i]);
 }

 #include<stdio.h>
 int main()
 {
     printf("%s\n", "Hello");
     char* s="Hello";
     for(int i=0; s[i]!='\0'; ++i)     
         printf("%c : %d\n", s[i], s[i]);
 }
```

# 포인터
- 메모리에 저장하는 값의 주소 위치
- *, &를 이용해서 코드에 표기 ex) int *n, printf("%d\n", &n);

# 문자열
- NULL('\0') 문자까지 포함
- 한글은 문자가 아닌 문자열