# Modern C++

### [Universal reference](https://isocpp.org/blog/2012/11/universal-references-in-c11-scott-meyers)
### Perfect forwarding
- what is the concept of forwarding ?
```c
template<typename T>
void func(T&& arg)
{
    // arg 은 lvalue
    static_cast<T&&>(arg); 
    // 10(rvalue) -> arg(lvalue) -> rvalue
    // x (lvalue) -> arg(lvalue) -> lvalue
    // static_cast<T&&>() => std::forward<T>() 와 동일
}
func(10);
func(x);
```
- variadic template 와 return 값도 전달하려면...
```c
template<typename F, typename ... Ts>
decltype(auto) LOG_FUNC(F f, Ts&& ... arg)
{
    return f(std::forward<Ts>(arg)...);   // parameter expansion 의 	
}
```
### Smart pointer
- RAII again
- polymophism
- unique_ptr : [how to implement for pImpl idiom?](https://www.fluentcpp.com/2017/09/22/make-pimpl-using-unique_ptr/) 
- shared_ptr : [how to cast?](https://stackoverflow.com/questions/1358143/downcasting-shared-ptrbase-to-shared-ptrderived)

### Lambda function
- review the global function
- how to capture ?
- [closure](https://en.wikipedia.org/wiki/Closure_(computer_programming))
- free variable
### auto
- how to check the type deduction ?
```c
  std::cout << type_id_with_cvr<T>().pretty_name() << std::endl;
  std::cout << type_id_with_cvr<decltype(param)>().pretty_name() << std::endl;
```
### const / constexpr
- compile time constant
- constexpr constructor
### Uniform initialize 
- [Initialization](https://en.cppreference.com/w/cpp/language/initialization)
- [copy initialization](https://en.cppreference.com/w/cpp/language/copy_initialization) 은 의도치 않은 형변환이 발생할 수 있으므로,    
  이를 막기 위해서, 암묵적 형변환을 막는 explicit 를 변환 생성자에 가한다.
- [aggregate](https://en.cppreference.com/w/cpp/language/aggregate_initialization)    
  생성자가 없어도, { } 로 초기화 가능한 타입을 aggregate 라고 함. ( 배열, 구조체 등 )
### initailzer_list
Initializer lists may be implemented as a pair of pointers or pointer and length.    
Copying a std::initializer_list does not copy the underlying objects.

### [user define literal](https://en.cppreference.com/w/cpp/language/user_literal)
```c
Meter operator""m (unsigned long long n) {
	cout << "operator m" << endl;
	Meter m(n);
	return m;
}
Meter v = 10m;	// operator""m(10) 을 호출함. 일반 개발자는 _ 로 시작하는 literal 를 만들어야 한다.
                // 가급적 사용하지 말자.
```
### if init ( since C++17 )
```c
if (int ret = foo(); ret == 0)
  cout << "ret is 0" << endl;
  
switch(int n=foo(); n){
  case 0:break;
  case 1:break;
}
```
### if constexpr ( since C++17 )
```c
template<typename T> void printv(T v) {
  if consexpr (is_pointer<T>::value)
    cout << v << " : " << *v << endl;
  else
    cout << v << " : " << v << endl;
```
### structure binding
```c
Point pt = {1,2};  auto [a,b] = pt;  auto& [rx, ry] = pt;
int x[2] = {1,2}; auto [e1, e2] = x;
tuple<int, short, double> t3(1,2,3.4); auto[a1, a2, a3] = t3;
```
### thread
### mutex, condition_variable, atomic
### future, promise, packaged_task
### boost::optional, boost::variant, boost:fibers

### link
- [cpp core guide](http://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines)
- [Idioms](https://en.wikibooks.org/wiki/More_C%2B%2B_Idioms)
- [cpprefernece](https://en.cppreference.com/w/)
- [modoo](https://modoocode.com/135)
- [soen](http://soen.kr/)
- [godbolt](https://godbolt.org/)
- [mingw](https://nuwen.net/)
- [Modern C++ Design](http://index-of.co.uk/C++/C++%20Design%20Generic%20Programming%20and%20Design%20Patterns%20Applied.pdf)
- [Effective C++](https://doc.lagout.org/programmation/C/Addison.Wesley.Effective.CPP.3rd.Edition.May.2005.pdf)
- [Effective Modern C++](https://moodle.ufsc.br/pluginfile.php/2377667/mod_resource/content/0/Effective_Modern_C__.pdf)