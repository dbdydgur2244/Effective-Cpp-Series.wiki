# What is 'move'?
## std::move, std::forward 이해하기
**std::move**와 **std::forward**에 대해 가장 먼저 알아야 할 점은, 이들 함수는 **실제로 어떤 동작을 수행하지 않는다**는 것이다. **단순히 캐스팅을 수행**하는 함수(함수 템플릿)일 뿐이다. std::move는 무조건 인자로 넘어온 값을 **rvalue reference로 캐스팅**해주고, std::forward는 **특정한 조건이 만족될 경우**에만 인자로 넘어오는 값을 **rvalue reference로 캐스팅**해준다.

## std::move
먼저 std::move의 동작부터 이해해보자. std::move의 동작을 간략하게 구현하면 아래와 같이 구현할 수 있다.

```c++
//C++ 11 스타일
template<typename T>
typename remove_reference<T>::type&&
move(T&& param)
{
    using ReturnType = typename remove_reference<T>::type&&;
    return static_cast<ReturnType>(param);
}

//C++ 14 스타일
template<typename T>
decltype(auto) move(T&& param)
{
    using ReturnType = remove_refernce_t<T>&&;
    return static_cast<ReturnType>(param);
}
```
std::move는 객체에 대한 **[universal reference]()**를 취해서 해당 오브젝트에 대한 rvalue reference를 돌려준다. type deduction 부분을 다루면서 짧게 언급하고 넘어갔었지만 T&&가 반드시 rvalue reference를 의미하는 것은 아니다. 이 경우 함수 호출시 넘어온 타입 T가 lvalue reference라면 T&&는 T 타입에 대한 lvalue reference를 의미하게 된다. 이런 경우 때문에 캐스팅을 하기 전 주어진 T타입으로부터 레퍼런스를 제거한 후(type_traits의 remove_reference 이용 - item 9 참조) 그 타입에 대한 rvalue reference로 캐스팅하여 리턴해줌으로써 항상 인자로 넘어온 객체의 rvalue reference를 리턴하도록 만들고 있다.

## std::move / std::forward를 적재적소에 사용하자
std::move는 인자를 무조건적으로 rvalue reference로 캐스팅하고, std::forward는 인자가 rvalue인지 체크해서 조건부로 rvalue reference로 변경한다.
여기서 조심해야하는 사항은 **universial Reference**는 **std::move**를 사용해서 **안되고**, **rvalue reference**에는 **std::forward**를 사용해서는 **안된다**.


> Reference
> 1. [std::move, std::forward 이해하기](https://github.com/jwvg0425/ModernCppStudy/wiki/item-23)
> 2. [Modern Effective C++ item 25 : std::move / std::forward 를 적재적소에 사용하자.](http://ozt88.tistory.com/39?category=118910)