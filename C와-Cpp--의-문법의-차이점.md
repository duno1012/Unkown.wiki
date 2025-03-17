<html>
<body>
<!--StartFragment--><html><head></head><body><p>C와 C++은 기본적으로 같은 뿌리를 둔 언어지만, C++은 C에 객체지향 프로그래밍(OOP) 개념과 다양한 추가 기능이 포함된 확장된 언어야. 주요 문법 차이점을 정리해볼게!</p>
<hr>
<h2>🔹 <strong>1. 변수 선언 위치</strong></h2>
<p>C에서는 <strong>변수 선언을 함수의 맨 앞에서만 가능</strong>하지만, C++에서는 <strong>아무 곳에서나 가능</strong>해.</p>
C언어는 변수를 최상단에 선언해야한다. - 이는 코드의 가독성, "자료형"이 같을 때만 한 번에 여러 변수를 가능. 자료형이 다르면 따로 선언!
<pre><code class="language-c">// C 코드 (함수 맨 앞에서만 선언 가능)
#include &lt;stdio.h&gt;

int main() {
    int x = 10;
    printf("%d\n", x);
    int y = 20;  // ❌ 오류 (C에서는 함수 맨 앞에서만 변수 선언 가능)
}
</code></pre>
<pre><code class="language-cpp">// C++ 코드 (어디서나 선언 가능)
#include &lt;iostream&gt;

int main() {
    int x = 10;
    std::cout &lt;&lt; x &lt;&lt; std::endl;
    
    int y = 20;  // ✅ C++에서는 문제없음
    std::cout &lt;&lt; y &lt;&lt; std::endl;
}
</code></pre>
<hr>
<h2>🔹 <strong>2. 입력과 출력</strong></h2>
<p>C++에서는 <code inline="">cout</code>과 <code inline="">cin</code>을 사용하여 입력과 출력을 처리할 수 있어.</p>
C에서의 표준 출력
<stdio.h> printf
%d → 정수 출력
%f → 실수 출력
%s → 문자열 출력, 
C에서의 표준 입력
scanf
scanf는 공백을 처리하지 못함 → 문자열 입력 시 gets 또는 fgets을 활용해야 함.
입력 버퍼 문제 발생 가능 → 입력을 받기 전에 fflush(stdin); 또는 getchar();를 사용하는 것이 좋음.
문자열 입력
scanf("%s", str); 또는 gets(str);
<pre><code class="language-c">// C 스타일 입출력
#include &lt;stdio.h&gt;

int main() {
    int x;
    printf("Enter a number: ");
    scanf("%d", &amp;x);
    printf("You entered: %d\n", x);
}
</code></pre>
<iostream> 
Cpp에서의 표준 출력 cout <<
printf와 달리 포맷 지정이 필요 없음.
타입을 자동으로 인식해서 출력

표준입력 cin >>
scanf처럼 주소 연산자(&)가 필요 없음.
데이터 타입을 자동으로 처리.
cout과 함께 쓰면 코드가 깔끔해짐.

문자열 입력
cin과 getline()을 사용할 수 있다.
cin >> 변수;는 공백에서 입력을 종료함.
여러 단어 입력이 필요하면 getline(cin, 변수);을 사용해야 함.
<pre><code class="language-cpp">// C++ 스타일 입출력
#include &lt;iostream&gt;

int main() {
    int x;
    std::cout &lt;&lt; "Enter a number: ";
    std::cin &gt;&gt; x;
    std::cout &lt;&lt; "You entered: " &lt;&lt; x &lt;&lt; std::endl;
}
</code></pre>
<hr>
<h2>🔹 <strong>3. <code inline="">struct</code>의 차이</strong></h2>
<p>C에서는 <code inline="">struct</code> 변수 선언 시 <code inline="">struct</code> 키워드를 붙여야 하지만, C++에서는 생략 가능해.</p>
<pre><code class="language-c">// C 코드
#include &lt;stdio.h&gt;

struct Person {
    char name[20];
    int age;
};

int main() {
    struct Person p1 = {"Alice", 25};  // C에서는 struct 키워드 필요
    printf("%s is %d years old\n", p1.name, p1.age);
}
</code></pre>
<pre><code class="language-cpp">// C++ 코드
#include &lt;iostream&gt;

struct Person {
    std::string name;
    int age;
};

int main() {
    Person p1 = {"Alice", 25};  // C++에서는 struct 키워드 없이 사용 가능
    std::cout &lt;&lt; p1.name &lt;&lt; " is " &lt;&lt; p1.age &lt;&lt; " years old\n";
}
</code></pre>
<html>
<body>
<!--StartFragment--><h2 data-start="1979" data-end="2002">C와 C++ 입출력 방식 비교</h2>

  | C (stdio.h) | C++ (iostream)
-- | -- | --
출력 함수 | printf("%d", num); | cout << num;
입력 함수 | scanf("%d", &num); | cin >> num;
문자열 입력 | scanf("%s", str); gets(str); | getline(cin, str);
형식 지정자 | 필요함 (%d, %f, %s) | 필요 없음 (자동 처리)
입출력 속도 | 빠름 | 느릴 수 있음 (동기화 해제 가능)


<!--EndFragment-->
</body>
</html>
<hr>
<h2>🔹 <strong>4. 함수 오버로딩 지원</strong></h2>
<p>C++에서는 같은 이름의 함수를 여러 개 정의할 수 있지만, C에서는 불가능해.</p>

1. 매크로(#define) 활용
<pre><code class="language-cpp">// C++ 함수 오버로딩
#include &lt;iostream&gt;

void print(int x) {
    std::cout &lt;&lt; "Integer: " &lt;&lt; x &lt;&lt; std::endl;
}

void print(double x) {
    std::cout &lt;&lt; "Double: " &lt;&lt; x &lt;&lt; std::endl;
}

int main() {
    print(10);     // Integer: 10
    print(10.5);   // Double: 10.5
}
</code></pre>
<p>C에서는 같은 이름의 함수를 여러 개 정의하면 오류가 발생해.</p>
<hr>
<h2>🔹 <strong>5. 객체지향 프로그래밍 (클래스 지원)</strong></h2>
<p>C는 구조체(<code inline="">struct</code>)만 지원하지만, C++에서는 <code inline="">class</code>를 사용하여 객체지향 프로그래밍(OOP)을 구현할 수 있어.</p>
<pre><code class="language-cpp">// C++ 클래스 예제
#include &lt;iostream&gt;

class Car {
public:
    std::string brand;
    int speed;

    void showInfo() {
        std::cout &lt;&lt; "Brand: " &lt;&lt; brand &lt;&lt; ", Speed: " &lt;&lt; speed &lt;&lt; " km/h\n";
    }
};

int main() {
    Car myCar;
    myCar.brand = "Toyota";
    myCar.speed = 120;
    myCar.showInfo();
}
</code></pre>
C에서 오버로딩을 흉내내는 방법
C에서는 함수 오버로딩이 불가능하지만, 매크로, void* 포인터, 함수 포인터, _Generic(C11) 등을 사용해 흉내낼 수 있음.

1. 매크로(#define) 활용
<pre><code class="language-cpp">
#include <stdio.h>

#define PRINT_INT(x) printf("정수: %d\n", x)
#define PRINT_DOUBLE(x) printf("실수: %.2f\n", x)

int main() {
    PRINT_INT(10);
    PRINT_DOUBLE(3.14);
    return 0;
}
</code></pre>

📌 단점: 타입을 직접 지정해야 하고, 디버깅이 어려움.

2. void*와 enum 활용
<pre><code class="language-cpp">
#include <stdio.h>

typedef enum { INT, DOUBLE } Type;

void print(void* value, Type type) {
    if (type == INT) {
        printf("정수: %d\n", *(int*)value);
    } else if (type == DOUBLE) {
        printf("실수: %.2f\n", *(double*)value);
    }
}

int main() {
    int a = 10;
    double b = 3.14;
    
    print(&a, INT);
    print(&b, DOUBLE);
    return 0;
}
</code></pre>

📌 단점:

타입을 수동으로 지정해야 함.
형 변환이 많아 가독성이 떨어짐.
3. C11의 _Generic 활용 (가장 C++스러운 방법)
C11에서는 _Generic을 사용해 함수 오버로딩을 흉내낼 수 있음.

<pre><code class="language-cpp">
#include <stdio.h>

#define print(x) _Generic((x), \
    int: print_int, \
    double: print_double \
)(x)

void print_int(int x) {
    printf("정수: %d\n", x);
}

void print_double(double x) {
    printf("실수: %.2f\n", x);
}

int main() {
    print(10);
    print(3.14);
    return 0;
}
</code></pre>

✔ _Generic을 이용하면 C에서도 타입에 따라 적절한 함수가 자동으로 호출됨.
✔ 하지만 C11 이상에서만 사용 가능하며, string 등 사용자 정의 타입 지원이 어려움.


Cpp는 변수를 원하는 위치 어디서나 선언 가능! 변수의 상수화는 const를 붙이면 된다! 특정함수가 포인터의 내용을 훼손하는 것을 방지하기 위해!
추가 내용
<html>
<body>
<!--StartFragment--><html><head></head><body><p>C와 C++에서 변수의 <strong>상수화</strong>(const, constexpr 등)는 비슷하지만, 일부 중요한 차이점이 있습니다. 각각 따로 설명해볼게요.</p>
<hr>
<h2>🟢 C에서 변수의 상수화</h2>
<h3>1. <code inline="">const</code> 키워드</h3>
<p>C에서는 <code inline="">const</code>를 사용하여 변수의 값을 변경할 수 없도록 만듭니다.</p>
<pre><code class="language-c">const int a = 10;  // a는 상수, 변경 불가능
a = 20;  // 오류 발생
</code></pre>
<p>하지만 <code inline="">const</code>는 <strong>기본적으로 진짜 상수(Constant)</strong> 가 아니라 <strong>읽기 전용 변수(Read-Only Variable)</strong> 입니다. 즉, 컴파일러는 변수처럼 메모리에 저장하지만, 값을 바꾸는 것을 막을 뿐입니다.</p>
<pre><code class="language-c">const int a = 10;
int* p = &amp;a;  
*p = 20;  // 컴파일 경고가 날 수도 있지만, 실행하면 a의 값이 변경될 수도 있음!
</code></pre>
<p><strong>완전한 상수화가 필요하다면 <code inline="">#define</code> 또는 <code inline="">enum</code>을 사용하는 것이 더 안전합니다.</strong></p>
<pre><code class="language-c">#define MAX 100  // 전처리기 상수, 메모리에 저장되지 않음
enum { SIZE = 50 };  // 컴파일 타임 상수, 메모리에 저장되지 않음
</code></pre>
<hr>
<h2>🔵 C++에서 변수의 상수화</h2>
<p>C++에서는 C보다 더 강력한 상수화 기능을 제공합니다.</p>
<h3>1. <code inline="">const</code> 키워드</h3>
<p>C++에서도 <code inline="">const</code>는 동일하게 동작하지만, C++에서는 <strong><code inline="">const</code>가 적용된 변수는 기본적으로 **내부적 수정이 불가능합니다.**</strong></p>
<pre><code class="language-cpp">const int a = 10;  
a = 20;  // 오류 발생
</code></pre>
<p>또한, <strong>C++에서는 <code inline="">const</code> 변수를 <code inline="">constexpr</code>과 함께 사용할 수도 있습니다.</strong></p>
<h3>2. <code inline="">constexpr</code> 키워드 (C++11 이상)</h3>
<p>C++에서는 <code inline="">constexpr</code>을 사용하여 <strong>컴파일 타임 상수(Constant Expression)를 생성할 수 있습니다.</strong></p>
<pre><code class="language-cpp">constexpr int a = 10;  // 컴파일 타임 상수
</code></pre>
<p><code inline="">constexpr</code>을 사용하면 <strong>무조건 컴파일 타임에 값이 결정되므로 더 최적화가 가능</strong>합니다.</p>
<p>예를 들어, <code inline="">const</code>와 <code inline="">constexpr</code>의 차이를 보면:</p>
<pre><code class="language-cpp">const int x = 10;  // 실행 시 결정될 수도 있음 (컴파일러에 따라 다름)
constexpr int y = 10;  // 무조건 컴파일 타임 상수
</code></pre>
<p>C에서는 <code inline="">constexpr</code>이 없기 때문에 <code inline="">const</code>를 써도 실행 시 결정될 수 있습니다.</p>
<hr>
<h2>🔥 추가적인 C++의 상수화 개념</h2>
<h3>3. 포인터 상수화</h3>
<p>C와 C++ 모두 포인터를 상수화할 수 있지만, C++에서는 상수 포인터가 더 자주 사용됩니다.</p>
<pre><code class="language-cpp">const int* p1 = &amp;a;   // p1은 변수 변경 불가 (*p1 변경 불가)
int* const p2 = &amp;a;   // p2는 주소 변경 불가 (p2 변경 불가)
const int* const p3 = &amp;a;  // p3는 값과 주소 모두 변경 불가
</code></pre>
<h3>4. <code inline="">constexpr</code> 함수 (C++11 이상)</h3>
<p>C++에서는 함수도 <code inline="">constexpr</code>로 선언할 수 있어 <strong>컴파일 타임에 계산이 가능</strong>합니다.</p>
<pre><code class="language-cpp">constexpr int square(int x) {
    return x * x;
}
constexpr int result = square(5);  // 컴파일 타임에 25로 변환
</code></pre>
<p>C에는 이런 기능이 없고, <strong>매크로 함수</strong>로 비슷하게 흉내낼 수 있습니다.</p>
<hr>
<h2>✅ 정리</h2>

  | C | C++
-- | -- | --
const | 변경 불가능한 변수 (그러나 완전한 상수는 아님) | 변경 불가능한 변수 (더 강력한 상수화 가능)
#define | 전처리기 상수 (메모리 X) | 가능하지만 constexpr이 더 추천됨
enum | 정수형 상수 대체 가능 | 사용 가능하지만 constexpr이 더 추천됨
constexpr | ❌ 없음 | ✅ 컴파일 타임 상수, 최적화 가능
constexpr 함수 | ❌ 없음 | ✅ 컴파일 타임에 계산 가능


<p>C++은 <strong>컴파일 타임 상수화를 더 강화하여 최적화할 수 있도록 발전</strong>한 반면, C에서는 <code inline="">const</code>를 조심해서 써야 한다는 차이가 있습니다.</p></body></html><!--EndFragment-->
</body>
</html>

<p>C에서는 구조체로 비슷한 기능을 구현할 수 있지만, 멤버 함수는 포함할 수 없어.</p>
<hr>
<h2>🔹 <strong>6. 동적 메모리 할당 (<code inline="">malloc</code> vs <code inline="">new</code>)</strong></h2>
<p>C에서는 <code inline="">malloc</code>을 사용하지만, C++에서는 <code inline="">new</code>를 사용할 수 있어.</p>
<pre><code class="language-c">// C: malloc 사용
#include &lt;stdio.h&gt;
#include &lt;stdlib.h&gt;

int main() {
    int* ptr = (int*)malloc(sizeof(int));  // 메모리 할당
    *ptr = 10;
    printf("%d\n", *ptr);
    free(ptr);  // 메모리 해제
}
</code></pre>
<pre><code class="language-cpp">// C++: new 사용
#include &lt;iostream&gt;

int main() {
    int* ptr = new int;  // 메모리 할당
    *ptr = 10;
    std::cout &lt;&lt; *ptr &lt;&lt; std::endl;
    delete ptr;  // 메모리 해제
}
</code></pre>
<hr>
<h2>🔹 <strong>7. <code inline="">namespace</code> 지원 (C++ 전용)</strong></h2>
<p>C++에서는 <code inline="">namespace</code>를 **사용하여 변수나 함수 이름 충돌을 방지할 수 있어. C에는 이 기능이 없어**.</p>
<pre><code class="language-cpp">#include &lt;iostream&gt;

namespace MyNamespace {
    int value = 42;
}

int main() {
    std::cout &lt;&lt; MyNamespace::value &lt;&lt; std::endl;  // 42 출력
}
</code></pre>
<hr>
<h2>🔹 <strong>8. 예외 처리 (<code inline="">try-catch</code> 지원)</strong></h2>
<p>C에서는 예외 처리를 지원하지 않지만, C++에서는 <code inline="">try-catch</code> 문을 사용할 수 있어.</p>
<pre><code class="language-cpp">#include &lt;iostream&gt;

int main() {
    try {
        throw "An error occurred!";
    } catch (const char* msg) {
        std::cout &lt;&lt; "Error: " &lt;&lt; msg &lt;&lt; std::endl;
    }
}
</code></pre>
<hr>
<h2>✅ <strong>정리: C vs C++ 차이점 요약</strong></h2>

기능 | C | C++
-- | -- | --
변수 선언 위치 | 함수 맨 앞 | 아무 곳에서나 가능
입출력 방식 | printf, scanf | cout, cin
struct 사용 | struct 키워드 필요 | struct 키워드 생략 가능
함수 오버로딩 | ❌ 지원 안 함 | ✅ 지원
객체지향 프로그래밍 | ❌ 구조체만 지원 | ✅ 클래스 지원
메모리 할당 | malloc, free | new, delete
네임스페이스 | ❌ 없음 | ✅ namespace 지원
예외 처리 | ❌ 없음 | ✅ try-catch 지원

### **객체 지향**
C 언어는 기본적으로 순서에 따라 절차대로 함수를 만들어 프로그래밍하는 절차 지향 프로그래밍 언어이다. 하지만 이렇게 절차대로 프로그래밍하게 되면 코드의 양이 방대해지고, 프로그램이 거대해져 관리가 어렵게 된다는 단점이 있기에, 이를 보완하고자 C 언어에 객체 지향이라는 개념을 도입하여 더 나은 확장 버전으로 탄생한 것이 바로 C++이다.

핵심은 C 언어는 객체 지향이 아니며, 이것이 이 둘의 가장 큰 차이이다.

* 객체 사용 여부 - C 언어는 입력과 출력에 함수를 사용하고, C++는 입출력에 객체를 사용한다.
* 코드 실행 - C++는 C의 확장자로 구축되었기 때문에 대부분의 C 코드를 실행할 수 있다. 그러나 C는 C++ 코드를 실행할 수 없다.
* 객체 지향의 특성 - C++는 객체 지향 프로그래밍 언어이므로 객체 지향의 특성인 [캡슐화, 상속, 다형성]을 가지고 있다. 하지만 C 언어는 이러한 특성을 지원하지 않는다.


<p>C는 절차 지향 언어이고, C++은 객체지향과 절차 지향을 모두 지원하는 언어라서 확장성이 더 높아. 하지만 C는 여전히 임베디드 시스템, OS 개발 등에 많이 사용돼! 어떤 용도로 사용할지에 따라 선택하면 돼 😊</p></body></html><!--EndFragment-->
</body>
</html>