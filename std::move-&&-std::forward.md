# std::move, std::forward 이해하기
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

```c++
Widget& w;

//이 경우 w의 타입이 Widget&(lvalue reference)이므로
//타입 추론에 의해 T&&는 Widget&로 취급받는다.
std::move(w);

//위에서 언급한 C++ 14 스타일 간략한 std::move 구현 코드
//위 호출에서 이 코드의 T와 T&&(param의 타입)는 모두 Widget&로 취급됨.
template<typename T>
decltype(auto) move(T&& param)
{
    //remove_reference_t<Widget&> = Widget
    //remove_reference_t<Widget&>&& = Widget&&
    //따라서 ReturnType = Widget&&
    using ReturnType = remove_refernce_t<T>&&;

    //Widget&&로 캐스팅해서 돌려주므로 객체에 대한 rvalue_reference가 됨
    return static_cast<ReturnType>(param);
}
```

std::move는 실제로 객체를 move시켜주는 것이 아니라는 점이 정말 중요하다. 계속 언급된 이야기지만 std::move는 단순히 rvalue reference로 캐스팅을 해줄 뿐이다. 즉, std::move는 실제로 move를 시켜주는 것이 아니라 단순히 move될 수 있는 조건만 갖추게 해주는 함수라는 것이다. 그리고 실제로도 rvalue reference로 인자를 넘겼다고 해서 무조건 move가 되는게 아니다. 아래 예제를 보자.

```c++
class Annotation
{
public:
    explict Annotation(const std::string text)
    : value(std::move(text))
    { }

private:
    std::string value;
}
```
이 클래스는 text의 값을 읽어서 복사해 저장한다. 즉, text의 값을 읽기만 하면 되므로 const 지정자를 붙이는 것이 적절해보인다.
그리고 인자로 넘어온 text 값은 value 멤버에 저장하는 용도이므로 std::move를 이용해서 깔끔하게 이동을 시키면 속도도 빠르고 좋을 것 같다. 하지만, 이 경우 std::move를 쓴다해도 실제로 move 연산이 호출되지 않는다. 왜 그럴까?

```c++
class string
{
public:
    ...
    //string의 생성자 중 2가지 - 복사/이동
    string(const string& rhs); //copy
    string(string&& rhs); //move
    ...
};
```
Annotation에서 멤버를 초기화할 때 std::move(text)의 결과로 text는 const std::string&& 타입으로 캐스팅되게 된다. 하지만 위의 std::string 생성자에서도 알 수 있듯이 move 생성자는 std::string&&을 타입으로 받고(일반적으로 move 생성자는 이동시킨 후 값을 수정해야할 필요가 있기 때문에 인자에 const 지정을 하지 않는다), 이 const의 차이 때문에 move 생성자는 호출될 수가 없다. 반면 copy 생성자가 인자로 받는 const string&과 const string&&은 서로 호환이 되기 때문에 의도와는 다르게 copy 생성자가 호출되어버리는 것이다. 프로그램의 동작 자체는 copy든 move든 똑같기 때문에 실제로 move가 호출되는지 copy가 호출되는 지 찾기도 힘들다.

따라서, 만약 move 연산을 허용하고 싶다면 객체의 타입으로 const를 지정해선 안되며, std::move는 단지 그게 move될 가능성이 있도록 만들어줄 뿐이지 실제로 move를 시키는 것도 move가 됨을 보장하는 것도 아니라는 점을 반드시 명심해야한다.

## std::forward
td::forward의 경우도 std::move와 그리 큰 차이는 없다. 다만 std::forward의 경우는 std::move와는 다르게 조건부로 rvalue reference로 캐스팅할 뿐이다. std::forward는 다음과 같이 universal reference 인자를 다른 함수로 전달하는 함수 템플릿에서 많이 쓰인다.

```c++
//lvalue, rvalue에 따라 다른 동작을 하는 함수
void process(const Widget& lvalArg);
void process(Widget&& rvalArg);

template<typename T>
void logAndProcess(T&& param)
{
    auto now = 
        std::chrono::system_clock::now();

    makeLogEntry("calling 'process'", now);
    process(std::forward<T>(param));
}

//lvalue, rvalue 넘긴 인자에 따라 다른 process가 호출되어야 한다.
logAndProcess(w);
logAndProcess(std::move(w));
```

위와 같은 상황에서 std::forward는 넘어온 인자가 lvalue냐 rvalue냐에 따라 process에 적절한 인자를 넘겨주는 역할을 한다. 만약 std::forward 없이 param을 그냥 넘긴다면, 기본적으로 param은 함수의 인자고 따라서 lvalue이므로(이름이 있다) 무조건 lvalue를 인자로 받는 process가 호출이 될 것이다. 따라서 인자로 넘어온 param이 rvalue로 초기화 됐을 때만 rvalue reference로 캐스팅하고 그렇지 않으면 캐스팅하지 않아야한다. std::forward가 하는 일이 바로 이 것이다. std::forward는 인자가 rvalue로 초기화되었을 때에만 rvalue로 캐스팅해준다.

std::forward는 인자로 넘어온 값이 rvalue로 초기화되었는지 아닌지를 판단하기 위해 template의 타입 인자 T를 활용한다. 이 T 타입 안에 인자로 넘어온 값이 rvalue인지 아닌지 판단할 수 있는 정보가 들어있고, std::forward는 그걸 이용해서 판단을 하는 것이다(그래서 std::forward의 템플릿 타입 인자로 T를 넘겨준다). 정확한 내용은 item 28에서 다룬다.

# std::move / std::forward를 적재적소에 사용하자
이곳을 우선 참고하자. [std::move, std::forward 이해하기](https://github.com/jwvg0425/ModernCppStudy/wiki/item-23)

## universal Reference에 std::move를 쓰지 말자.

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
위 코드를 보면 이해할 수 있지만, universial reference에는 lvalue의 reference도 전달 가능하다. 따라서 기존에 사용하던 lvalue가 전달될 수 있다. 그런데 setName에서 전달받은 universial reference를 std::move를 사용하여 강제 rvalue reference화 하고 있다. 그러면 rvalue reference를 받은 string class는 읽기전용 rvalue라고 간주하여 move 연산을 수행해버린다. 그러면 기존에 사용하던 n의 정보는 모두 날라간다. 이런 위험을 방지하기 위해서 universial reference와 std::move를 같이 쓰면 안된다. 대신 lvalue와 rvalue를 분명히 파악할 수 있는 환경에서 각각에 대한 함수를 오버로딩하여 만들어 주는 방법을 생각해 볼 수 있다

```c++
class Widget{
public:
   //lvalue는 복사생성자가 호출되도록
   void setName(const std::string& newName)
   { name = newName; }

   //rvalue는 move생성자가 호출되도록
   void setName(std::string&& newName)
   { name = std::move(newName); }
}
```

하지만 오버로딩은 생각보다 비용이 큼-> universal reference를 쓰되 **std::forward**를 사용하자!
하지만 universial reference 인자에 무조건 std::forward를 쓰는건 또 문제라고 한다. 한 함수에서 받은 인자를 **여러번 사용**해야하는 경우가 그렇다.
이 부분에 한해서는 rvalue reference건 universial reference건 동일하게 적용되니 주의깊게 보자.

```c++
template<typename T>
void setSignText(T&& text)//universial reference로 인자를 받았다.
{
   sign.setText(text);    //여기서 std::forward를 쓰면 아래에서 쓸수가 없다.

   auto now = std::chrono::system_clock::now();
   //더 이상 같은 변수를 쓸 일이 없다고 생각될 때 std::forward(or move)를 사용하자.
   signHistory.add(now, std::forward<T>(text));
};
```

## 받은 인자를 값으로 리턴해야되는 경우
인자를 rvalue reference로 받았고 리턴은 value타입으로 해야되는 경우, 우리는 리턴값을 따로 만들어서 반환해야한다. 이때 std::move 또는 std::forward를 사용하는 것이 좋다.

```c++
//rvalue reference를 사용하는 operator+
Matrix operator+(Matrix&& lhs, Matrix&& rhs)
{
   lhs += rhs;
#ifdef _CASE1
   return lhs;  
#elseif _CASE2
   return std::move(lhs);
#endif
}
```
rvalue reference역시 lvalue라는 것을 상기해보자. CASE1처럼 lhs를 그대로 반환하면 Matrix의 복사 생성자가 호출되어 리턴 값을 생성한뒤 반환할 것이다. 하지만 Matrix에 훨씬 효율적인 move 생성자가 있다면 어떨까? 기껏 rvalue reference를 받았는데 아깝지 않은가? 그래서 우리는 std::move를 사용하는 CASE2를 떠올리게 된다. move 생성자가 있다면 CASE2가 훨씬 빠를 것이다! move생성자가 없어도 rvalue reference를 통해 복사생성자 호출하는 것이 가능하다. 게다가 나중에 move 생성자가 생기면 따로 코드를 바꾸지 않아도 알아서 최적화를 해주니 std::move를 안쓸 이유가 없다.

universial reference에서도 완전히 똑같은 이유에서 값 반환을 std::forward로 해주는 것이 좋다.

```c++
template<typenameT>
Fraction reduceAndCopy(T&& frac) // 인자로 universial reference
{
   frac.reduce();
#ifdef _CASE1
   return frac;  
#elseif _CASE2
   return std::forward<T>(frac); // 반환에 std::forward
#endif
}
```
CASE1의 경우에서 인자로 무엇이 들어오건간에 반환값은 무조건적으로 복사를 통해 생성될 것이다.

그렇다고 모든 값 반환에 std::move/forward를 써선 안된다.
여기까지 온사람들은 값반환 함수만 보면 헥헥거리면서 std::move/forward로 바꾸고 싶은 욕망을 통제할 수 없을 것이다. 하지만 참아야한다. std::move/forward가 모든것을 최적화 시키지 않는다. 오히려 더 구린 성능을 발휘할 수도 있다!

```c++
Widget makeWidget()
{
   Widget w;
   ...
#ifdef _CASE1
   return w;
#elseif _CASE2
   return std::move(w);
#endif
}
```
의식의 흐름을 따라 주석을 작성했지만, 그렇게 생각하면 안된다고 scott meyers님이 신신당부를 하신다. 이유는 c++의 흑막 최적화 위원회 때문이다! 저기서 std::move를 쓰면 최적화 위원회에서 RVO요원이...는 죄송합니다. 함수의 반환값이 함수내의 지역변수인 경우 따로 저장공간에 복사를 해서 반환하는 것은 쓸데없이 공간을 낭비하는 것처럼 생각되지 않은가? 그래서 최적위에서는 반환 저장소대신 그냥 지역변수의 주소그대로를 전달하는 최적화를 생각해냈다. 이것이 return value optimization(이하 RVO)이다. 이것은 C++의 표준으로 오래전부터 전해져 내려왔다.

RVO는 발동 조건이 있다. 우선 지역 변수의 타입이 함수의 반환 타입과 동일할 것. 그리고 반환되는 값이 지역변수일 것. 이것만 충족시켜주면 RVO가 발동한다. RVO는 기존에 쓰던 저장공간을 그대로 전달하니까 복사하거나 move하는 것보다도 훨씬 더 매우 좋다. 그럼 다시 마음속에 RVO를 간직한 채로 makeWidget함수를 보자. CASE1의 경우 반환하는 지역변수가 반환타입이랑 동일하므로 RVO의 발동 조건을 모두 만족시킨다. 코드는 simple하지만 매우 효과적인 기능을 기대할 수 있다.

CASE2의 경우는 반환 값이 함수내의 지역변수라는 조건에 위배된다. 그래서 RVO가 진행되지 않고, w에 대한 move 생성자를 호출하여 반환값을 새로 만들어낸다. RVO에 비하여 불필요한 move가 발생하므로 최적의 코드라 말하기 어렵다. 따라서 리턴값과 같은 타입의 지역변수를 반환하는 경우 std::move를 사용하는 대신 그대로 반환시키는 것이 RVO에 의해 이득이다. 하지만 RVO는 최적화 기술이다. RVO조건이 맞아도 컴파일러가 적합한 저장소를 찾기 힘든 경우가 발생할 수 있다. 그렇게 되면 결국 copy나 move연산을 피할 수 없을 것인데, 그렇다면 역시나 std::move를 사용하는 편이 안전하지 않을까? ㄴㄴ다. RVO를 만족하지만 return 값으로 특정할 저장소를 찾기 힘든경우 컴파일러는 모든 가능한 return 지역변수들을 rvalue reference로 캐스팅하여 반환하도록 한다.

```c++
Widget makeWidget()
{
   Widget w;
   ...
   return w;  //컴파일러는 이 코드를 return std::move(w); 로 변환한다.
}
```
따라서 어떤 경우에도 지역변수 리턴값을 std::move로 변경하는 것은 별 도움이 안된다. 오히려 컴파일러를 귀찮게할 뿐이다. std::move와 std::forward를 써야할 곳과 쓰지 말아야할 곳을 잘 구분해서 알아두도록 하자.

> Reference
> 1. [std::move, std::forward 이해하기](https://github.com/jwvg0425/ModernCppStudy/wiki/item-23)
> 2. [Modern Effective C++ item 25 : std::move / std::forward 를 적재적소에 사용하자.](http://ozt88.tistory.com/39?category=118910)