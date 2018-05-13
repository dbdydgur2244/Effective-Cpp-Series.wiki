# Lvalue와 Rvalue

우선 다음 구절을 기억하며 이 글을 보는 것이 좋다.
> "Lvalueness 혹은 Rvalueness 개념은 전적으로 표현법이며 객체와 무관하다".

기본은 **대입할 때에 rvalue는 오른쪽에만 올 수 있는 식, lvalue는 양쪽에 모두 가능한 식**라는 것이다. 

## Lvalue
`Lvalue` 는 객체를 참조하는 표현식이다 [메모리 위치를 가지고 있다][The C Programming Language - Kernighan and Ritchie].

## Rvalue
C++ 표준은 `r-value` 정의할때, 제외 개념으로 처리하고있느데, 다음과 같다. 
"모든 표현식은 `Lvalue` 거나 `Rvalue`이다".  고로, `Rvalue` 는 `Lvalue` 가 아닌 모든것이다. 
정확하게 말하자면, 구분가능한 메모리 영역을 가지는 객체를 나타낼 필요가 없는 표현식이다.

### Rvalue reference

우측값 참조를 통해서 해결할 수 있는 문제

> 1. "move" 의 구현 (move semantics)
> 2. 완벽한 전달(perfect forwarding)

예시 코드

```c++
int&& sum(int a, int b)
{   
    return a + b;
}

int main()
{   
    int&& r = sum(1, 2);
    cout << r << endl;
    return 0;
}
```

rvalue인 `a + b`는 해당 수식이 소멸되는 시점에 사라져야 하지만, `rvalue reference`로 참조하게 되면 lifetime이 연장되어 존재하게 된다.

이러한 value 유형을 `xvalue` ("eXpiring" value) 라고 한다. 

xvalue는 lvalue처럼 identity를 갖지만 추가로 movability를 갖는다.
lifetime이 끝나도 identity가 유지되는 한 존재하게 된다.
(기존의) lvalue와 xvalue를 묶어서 glvalue("generalized" lvalue) 라고 부른다.

glvalue는 identity가 있다는 특징이 있다.
기존의 rvalue는 임시적이고 identity를 갖지 않지만, xvalue가 등작했기 때문에 xvalue까지를 포함하여 rvalue라고 한다.
대신 xvalue가 아닌 rvalue들을 prvalue (pure rvalue) 라고 부른다.

## Points on Lvalues  and Rvalues

1. Numeric literals, 3 과 3.14159, 이것들은 Rvalues 이다. character literals, 예를 들면 'a' 도 마찬가지이다. 

2. enumeration 상수 구분자는 Rvalue 이다.
   예를 들면

   ```c++
   enum Color { red, green, blue };
   Color enumColor;
   enumColor = green;  // Fine
   blue = green;       // Error. blue is an Rvalue
   ```

3. binary + 연산자의 결과는 항상 Rvalue 이다. 

4. 단항 & (address-of) 연산자는 그것의 피연산자로 Lvalue 를 필요로 한다. 즉, &n는 n이  Lvalue 인 경우에만 유효한 표현식이다. 그러므로, &3 같은 표현식은 에러이다. 다시한번 말하자면, 3 은 객체를 참조하고 있지 않다.그러므로 그것은 주소를 이용해서 불러낼수 없다. 비록 단항 & 연산자가 피연산자로 Lvalue 를 필요로 하지만, 그 결과는 Rvalue 이다.

   ```c++
   int n, *p;
   p = &n;  // Fine 
   &n = p;  // Error: &n is an Rvalue
   ```

5. unary & 과는 대조적으로, unary * 는 그 결과로 lvalue 를 만들어 준다. non-null(유효한) 포인터 p 는 항상 객체를 가르킨다. 그러므로 *p 는 lvalue 이다. 
   예를 들면: 

   ```c++
   int a[N];
   int *p = a;
   *p = 3;        // Fine.      
   // 그 결과가 Lvalue 이긴 하지만, 피 연산자는 Rvalue 가 될수도 있다.
   *(p + 1) = 4;  // Fine. (p+1) 는 Rvalue
   ```

6.  리턴타입이 오직 참조인 경우에만 함수 호출은 Lvalue 이다.

   ```c++
   int& GetBig(int& a, int& b)    // 함수 호출을 Lvalue 로 만들기 위해 참조를 반환     
   {         
       return ( a > b ? a : b );     
   }      
   int main(void)     
   {
       int i = 10, j = 50;
       GetBig( i, j ) *= 5;
       // 여기서, j = 250. GetBig() 은 j의 참조를 리턴한다.
       // 그리고 그것에 5가 곱해진것으로 저장된다. 
   } 
   ```


> 참고 문서
>
> 1. [쭌안아빠: Lvalue 와 Rvalue 정리](http://jeremyko.blogspot.kr/2012/08/lvalue-rvalue.html)
> 2. [IGNITER: 오른값 참조 (rvalue reference), move 연산](http://llnntms.tistory.com/9)
> 3. [미카프로젝트: rvalue reference 가 항상 유익하지 않다?](http://spikez.tistory.com/305)