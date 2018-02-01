# Alias Declaration
결론은 c++11부터는 `using`을 사용하자이다.
이유는 다음과 같다.

1. `typedef`의 경우 template의 경우 함께 사용할 수 없다고 한다. 
2. 가독성이 증가한다. 
3. 함수포인터의 경우 더 편하게 작성이 가능하다.


## Template 경우
using을 사용하는 경우
```c++
template <size_t N>
using Vector = Matrix<N, 1>;
```
typedef를 사용하는 경우
```c++
template <size_t N>
struct Vector{
    typedef Matrix<N, 1> type;
};
```

## 가독성

```c++
typedef pair <int, int> ii; // typedef c++98까지
using ii = pair <int, int>; // using c++11부터
```
`=`으로 구분을 할 수 있어서 가독성의 부분에서 더 좋다.

## 함수 포인터

```c++
typedef void (*fp)(int); 
using fp = void (*)(int);
```
훨씬 더 간단하고 가독성이 좋다.
