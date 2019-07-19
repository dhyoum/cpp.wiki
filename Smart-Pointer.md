### Smart pointer
> 다른 객체의 포인터를 가지고 있는 객체
- RAII again
- polymophism
- unique_ptr : 자원 독점    
  : [how to implement for pImpl idiom?](https://www.fluentcpp.com/2017/09/22/make-pimpl-using-unique_ptr/) 
- shared_ptr : 자원 공유    
    - [how to cast?](https://stackoverflow.com/questions/1358143/downcasting-shared-ptrbase-to-shared-ptrderived) 
    - enable_shared_from_this : 어떤 객체가 자기자신의 shared_ptr 을 member 변수로 가지고 있는 경우사용 
- weak_ptr : 자원 미소유
    - shared_ptr 의 상호참조 문제점을 보완 해결하기 위해서 

> 임의의 함수가 객체를 만들어서 주는 경우에는 항상 unique_ptr 을 사용하자.