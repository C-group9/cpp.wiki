복사생성자: 객체가 생성될 때 다른 객체를 복사해서 초기화하는 생성자, 복사생성자는 기본적으로 shallow copy를 수행함으로 해당 객체의 크기가 큰 경우 성능적인 문제가 발생 가능 

* 복사 생성자를 사용하여 person객체 복사
```ruby
#include <iostream>
#include <string>
using namespace std;

class Person {
public:
    string name;
    int age;

    // 일반 생성자
    Person(string name, int age) : name(name), age(age) {
        cout << "Person(" << name << ", " << age << ")이 생성되었습니다." << endl;
    }

    // 복사 생성자
    Person(const Person& other) : name(other.name), age(other.age) {
        cout << "복사 생성자 호출: " << name << ", " << age << endl;
    }
};

int main() {
    // 일반 생성자를 사용하여 객체 생성
    Person person1("홍길동", 30);

    // 복사 생성자를 사용하여 person1의 복사본을 만듦
    Person person2 = person1;

    // 복사 생성자를 사용하여 함수의 인자로 객체를 전달
    // 이 경우 복사 생성자가 호출되어 person2의 복사본이 생성됩니다.
    // 하지만 이 예제에서는 해당 과정을 보여주는 별도의 함수를 정의하지 않았으므로,
    // 실제로 함수 호출을 통한 복사 생성자의 사용은 여기서 다루지 않습니다.

    return 0;
}
```

***
복사대입연산자: 객체간의 내용을 복사할 때 사용, 한 객체를 다른 객체에 할당할 때 호출됨, 복사생성자와 달리 대상 객체가 이미 초기화된 상태에서 사용됨

* 복사대입연산자를 사용하여 복사
```ruby
#include <iostream>
#include <cstring>
using namespace std;

class Person {
private:
    char* name;
    int age;

public:
    // 생성자
    Person(const char* name, int age) : age(age) {
        this->name = new char[strlen(name) + 1];
        strcpy(this->name, name);
    }

    // 소멸자
    ~Person() {
        delete[] name;
    }

    // 복사 생성자 (깊은 복사)
    Person(const Person& other) : age(other.age) {
        name = new char[strlen(other.name) + 1];
        strcpy(name, other.name);
    }

    // 복사 대입 연산자 (깊은 복사)
    Person& operator=(const Person& other) {
        if (this != &other) { // 자기 대입 검사
            delete[] name; // 기존 메모리 해제
            name = new char[strlen(other.name) + 1];
            strcpy(name, other.name);
            age = other.age;
        }
        return *this; // 객체 자신의 참조 반환
    }

    void print() const {
        cout << "이름: " << name << ", 나이: " << age << endl;
    }
};

int main() {
    Person person1("홍길동", 30);
    Person person2("임꺽정", 25);

    person2 = person1; // 복사 대입 연산자 호출
    person2.print(); // "이름: 홍길동, 나이: 30" 출력

    return 0;
}
```