# ios_base::sync_with_stdio
`ios_base::sync_with_stdio(false)`를 하면 실행 속도를 증가시키는데 이는 side effect 효과 때문이다.
C와 C++의 standard stream의 synchronization 기능을 끄는 것이다.
고로 `printf`-family functions call이 필요없다면 이것을 사용하는 것이 좋다.


# cin.tie(NULL);
Tied streams ensure that one stream is flushed automatically before each I/O operation on the other stream.
If cin and cout are tied, you can expect the output to be flushed (i.e., visible on the console) before the program prompts input from the user. If you untie the streams, the program might block waiting for the user to enter their name but the "Enter name" message is not yet visible (because cout is buffered by default, output is flushed/displayed on the console only on demand or when the buffer is full).

So if you untie cin from cout, you must make sure to flush cout manually every time you want to display something before expecting input on cin.

In conclusion, know what each of them does, understand the consequences, and then decide if you really want or need the possible side effect of speed improvement.

> 요약하자면 Tied stream은 cin과 cout이 tied된 경우 output이 flushed되는 것을 기대할탠데 이것을 꺼버리면 안된다는 것이다.
고로 쓰지말자.


