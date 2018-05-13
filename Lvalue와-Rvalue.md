# Lvalue와 Rvalue

우선 다음 구절을 기억하며 이 글을 보는 것이 좋다.
> "Lvalueness 혹은 Rvalueness 개념은 전적으로 표현법이며 객체와 무관하다".

`Lvalue` : `Lvalue` 는 객체를 참조하는 표현식이다 [메모리 위치를 가지고 있다] [The C Programming Language - Kernighan and Ritchie].
`Rvalue` : C++ 표준은 `r-value` 정의할때, 제외 개념으로 처리하고있느데, 다음과 같다. "모든 표현식은 `Lvalue` 거나 `Rvalue`이다" 고로, `Rvalue` 는 `Lvalue` 가 아닌 모든것이다. 정확하게 말하자면, 구분가능한 메모리 영역을 가지는 객체를 나타낼 필요가 없는 표현식이다(임시로 존재하는것일수 있다).


> [쭌안아빠: Lvalue 와 Rvalue 정리](http://jeremyko.blogspot.kr/2012/08/lvalue-rvalue.html) \
  [IGNITER: 오른값 참조 (rvalue reference), move 연산](http://llnntms.tistory.com/9) \
  [미카프로젝트: rvalue reference 가 항상 유익하지 않다?](http://spikez.tistory.com/305)