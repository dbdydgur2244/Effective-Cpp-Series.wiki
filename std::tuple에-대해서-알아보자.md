# 여기서 알아보자
[[TR1] tuple class](http://egloos.zum.com/sweeper/v/2994673)


**c++17**부터는 다음과 같은 방식으로 사용할 수 있다.
```c++
std::tuple<int, int> fooTwo(int inValue)
{
    return std::make_tuple(inValue * 2, inValue * 3);
}

int main()
{
    auto[answer, number] = fooTwo(9);
}
```
너무 쿨한 방식이다...... 너무 좋다