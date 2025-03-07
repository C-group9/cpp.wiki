# C언어와 C++의 문법적 차이
## 1. 입출력

> C: printf와 scanf 사용
```ruby
# include <studio.h>

int main(){
  printf("enter a number:");
  scanf("%d", &num);
  printf("You entered: %d\n", num);
  retrun 0;
}
```

> C++: cout와 cin사용
```ruby
# include <iostream>
using namespace std;
 
int main() {
    int num;
    cout << "Enter a number: ";
    cin >> num;
    cout << "You entered: " << num << endl;
retrun 0;
```

## 2. 변수 선언 위치
 
> C: 반드시 블록의 맨 처음에서 선언
```ruby
#include <stdio.h>

int main() {
    int a = 10;  // OK
    printf("%d\n", a);
    return 0;
}
```

> C++: 어디서든 변수 선언 가능
```ruby
#include <iostream>
using namespace std;

int main() {
    int a = 10;
    cout << a << endl;

    int b = 20;
    cout << b << endl;
    
    return 0;
}
```

## 3. 함수 overloading

> C: overloading 불가능

> C++: 같은 함수 이름으로 매개변수만 다르게 정의 가능
```ruby
#include <iostream>
using namespace std;

int add(int a, int b) { return a + b; }
double add(double a, double b) { return a + b; }

int main() {
    cout << add(3, 4) << endl;
    cout << add(3.5, 4.2) << endl;
    return 0;
}
```

## 4. class 및 객체지향 기능
* 절차지향인 C언어와 달리 C++은 class를 지원하여 캡슐화 및 객체지향 프로그래밍 가능

## 5. namespace
* namespace는 어떤 변수나 함수의 소속을 알려주는 기능을 수행
 C언어와 달리 C++에서는 식별자의 이름이 같을 수 있기에 namespace를 사용하여 혼동방지
```ruby
#include <iostream> 
namespace A {
	int num = 10;
}
namespace B {
	int num = 20;
	int num2 = 7;
}

using namespace B;

int main() {
	int num = 30;
	std::cout << "main num : " << num << std::endl;
	std::cout << "A num : " << A::num << std::endl;
	std::cout << "B num : " << B::num << std::endl;
	std::cout << "B num2 : " << num2 << std::endl;
	return 0;
}
```