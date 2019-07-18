#### Legacy grammer
- function pointer
```c
void (*f)(int);
```
- member function pointer ( .* , ->* : member access operator )
```c
  void (Class:*f) (int);
  Dialog dlg; (dlg.* f)(20);
  Dialog* pDlg; (pDlg->* f)(20);
```
- [operator new](https://en.cppreference.com/w/cpp/memory/new/operator_new) : 
  - 사용자 정의 메모리 할당 방식 사용 가능 : 첫번째 인자는 size_t 로 해야함.
- placement new
  - 생성자만 호출하기 위해서 만든 operator new() 함수이다. 
  - 사실 생성자만을 call 하는 코드를 작성할 수 없으므로, new 를 호출하되    
    operator new 를 overloading 해서 메모리 할당하는 과정을 없앤것
  - 인자가 2개이상이고, 내부에 메모리할당이 없음.
  - 마찬가지로, operator delete operator new[] 등도 같이 고려해야함.
```c
  // void* operator new(size_t sz, void* p) { return p; } 
  // c++ 표준에 있음으로 별도로 구현 필요 없음.
  Point* p = static_cast<Point*>(operator new(sizeof(Point))); // allocate memory
  new(p) Point();     // call initializer 
  p->~Point();        // call destructor
  operator delete(p);  // dealloc memory
```
```c
  Point* p1 = new Point(0, 0);
  Point* p2 = static_cast<Point*>(operator new(sizeof(Point) * 10)); // 1 argument
  for (int i = 0; i < 10; i++)
    new (&p2[i]) Point(0, 0);  // placement new ( 2 arguments )
  for (int i = 0; i < 10; i++)
    p2[i].~Point();
  operator delete(p2);

// after C++11 using braced-init-list
Point *p3 = new Point[3]{ {0,0}, {1,1}, {2,2} }; 
```