## 1. 정의
***

* 객체: 클래스에서 정의한 것을 토대로 메모리에 할당된 것으로 프로그램에서 사용되는 데이터 또는 식별자에 의해 참조되는 공간을 의미

* 클래스: 특정 개체를 생성하기 위해 변수와 메소드를 정의하는 틀

* 인스턴스: 실행중인 임의의 프로세스, 클래스의 현재 생성된 object

* 객체지향 프로그래밍: 프로그래밍에서 필요한 데이터를 추상화시켜 상태와 행위를 가진 객체로 만들고 객체들간의 상호작용을 통해 logic을 구성하는 프로그래밍 방법

   ![20240425_133039](https://github.com/user-attachments/assets/77fa675f-7621-41cb-960d-1309ae03be60)   

* 위 사진을 보면 자동차와 오토바이는 모두 이동수단이며 모든 이동수단은 전진과 후진을 할 수 있다는 공통점을 가진다. 하위 클래스들의 공통적인 기능(전진과 후진)을 추출하여 이동수단이라는 상위 클래스에 정의된다.

> wikipedia 참고

## 2. 객체지향 프로그래밍의 핵심적인 특징
***

* 객체지향 프로그래밍에서 객체는 클래스의 인스턴스.  
클래스 객체는 자료와 그 자료를 다루는 명령의 조합을 포함하여 객체가 메시지를 받고 자료를 처리하며 메시지를 다른 객체로 보낼 수 있도록 함

### 1). 캡슐화

* 데이터와 메소드를 하나의 객체로 묶고 외부에서 직접 접근하지 못하도록 보호하는 것
* 객체는 속성과 행동으로 이루어지기에 객체의 속성과 행동에서 객체 사용자에게 꼭 필요한 것만 노출 하는 
 private 변수, getter/setter 사용
``` ruby
class BankAccount:
    def __init__(self, owner, balance):
        self.owner = owner
        self.__balance = balance  # __로 시작하는 변수는 private

    def deposit(self, amount):
        self.__balance += amount

    def get_balance(self):
        return self.__balance  # 직접 접근 대신 메서드 사용

account = BankAccount("Alice", 1000)
print(account.get_balance())  # 1000 
```


### 2). 상속

* 기존 클래스의 속성과 메소드를 새로운 클래스가 물려받는 기능 (부모 클래스와 자식 클래스)
* 코드 재사용성을 높이고 유지보수를 용이하게 함
``` ruby
class Animal:
    def speak(self):
        print("소리를 냅니다.")

class Dog(Animal):  # Animal을 상속받음
    def speak(self):
        print("멍멍!")

dog = Dog()
dog.speak()  # 멍멍!

```

### 3). 다형성

* 같은 메소드가 객체에 따라 다르게 동작하는 특징
* overriding, overloading
``` ruby
class Bird:
    def fly(self):
        print("새가 난다.")

class Eagle(Bird):
    def fly(self):
        print("독수리가 높이 난다.")  # 메서드 오버라이딩

eagle = Eagle()
eagle.fly()  # 독수리가 높이 난다.

```

### 4). 추상화

* 공통된 요소나 중요한 기능을 간추려 내는 작업
* 불필요한 부분은 숨기고 필요한 부분만 선택하는 작
* abstract class를 사용하여 설계 가능

``` ruby
from abc import ABC, abstractmethod

class Vehicle(ABC):
    @abstractmethod
    def move(self):
        pass

class Car(Vehicle):
    def move(self):
        print("자동차가 달립니다.")

my_car = Car()
my_car.move()  # 자동차가 달립니다.

```
> Chat GPT 참고
## 3. 객체지향 프로그래밍의 장단점
| 장점 |
|------|
| * 코드 재사용성이 높아 유지보수가 쉬움 |
| * 데이버 보호 및 보안성이 향상됨 |
| * 코드의 직관성과 가독성이 좋음 |
| * 대규모 프로젝트 관리에 유리함 |


| 단점 |
|------|
| * 절차지향보다 초기 설계가 복잡함 |
| * 실행속도가 상대적으로 느릴 수 있음 |
| * 객체간의 관계가 복잡해지면 디버깅이 어려울 수 있음 |

> Chat GPT 참고