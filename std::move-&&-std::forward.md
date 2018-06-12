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
std::move는 객체에 대한 [universal reference](https://github.com/jwvg0425/ModernCppStudy/wiki/item-24)를 취해서 해당 오브젝트에 대한 rvalue reference를 돌려준다. T&&가 반드시 rvalue reference를 의미하는 것이 아니다. 따라서 캐스팅을 하기 전 주어진 T타입으로부터 레퍼런스를 제거한 후 그 타입에 대한 rvalue reference로 캐스팅하여 리턴해줌으로써 항상 인자로 넘어온 객체의 rvalue reference를 리턴하도록 만들고 있다.

# std::move / std::forward를 적재적소에 사용하자
std::move는 인자를 무조건적으로 rvalue reference로 캐스팅하고, std::forward는 인자가 rvalue인지 체크해서 조건부로 rvalue reference로 변경한다.
여기서 조심해야하는 사항은 **universial Reference**는 **std::move**를 사용해서 **안되고**, **rvalue reference**에는 **std::forward**를 사용해서는 **안된다**.

## universial Reference에 std::move를 쓰지말자.
```c++
class Widget{
public:
   template<typename T>
   void setName(T&& newName)      //T&&는 universial reference
   { name = std::move(newName); } //move로 넘긴다.
                                  //컴파일은 되나 Baaaaaaad!!

private:
   std::string name;
   std::shared_ptr<SomeDataStructure> p;
};

std::string getWidgetName();  //factory함수
...
Widget w;
auto n = getWidgetName(); 
w.setName(n);   //인자로 lvalue가 전달되었다.
                //하지만 내부적으로 std::move하니 n의 내용은 지워진다.
...
n.DoSomthing(); //error!
```
위 코드를 보면 이해할 수 있지만, universial reference에는 lvalue의 reference도 전달 가능하다. 따라서 기존에 사용하던 lvalue가 전달될 수 있다. 그런데 setName에서 전달받은 universial reference를 std::move를 사용하여 강제 rvalue reference화 하고 있다. 그러면 rvalue reference를 받은 string class는 읽기전용 rvalue라고 간주하여 move 연산을 수행해버린다. 그러면 기존에 사용하던 n의 정보는 모두 날라간다. 이런 위험을 방지하기 위해서 universial reference와 std::move를 같이 쓰면 안된다. 대신 lvalue와 rvalue를 분명히 파악할 수 있는 환경에서 각각에 대한 함수를 오버로딩하여 만들어 주는 방법을 생각해 볼 수 있다.

> Reference
> 1. [std::move, std::forward 이해하기](https://github.com/jwvg0425/ModernCppStudy/wiki/item-23)
> 2. [Modern Effective C++ item 25 : std::move / std::forward 를 적재적소에 사용하자.](http://ozt88.tistory.com/39?category=118910)