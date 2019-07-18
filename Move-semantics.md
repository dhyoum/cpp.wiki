### Move semantics
- ownership move
- casting
- rule of 5, noexcept
- POD / trivial
```c
static_cast<int&&>() => std::move()
```
- call by value 에 의한 함수동작도 나쁘지 않다. ( 추가비용 : move 1회 )
```c
void setObject(Object o) { obj = move(o); }
```