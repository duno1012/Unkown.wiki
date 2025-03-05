<html>
<body>
<!--StartFragment--><html><head></head><body><p>C와 C++은 기본적으로 같은 뿌리를 둔 언어지만, C++은 C에 객체지향 프로그래밍(OOP) 개념과 다양한 추가 기능이 포함된 확장된 언어야. 주요 문법 차이점을 정리해볼게!</p>
<hr>
<h2>🔹 <strong>1. 변수 선언 위치</strong></h2>
<p>C에서는 <strong>변수 선언을 함수의 맨 앞에서만 가능</strong>하지만, C++에서는 <strong>아무 곳에서나 가능</strong>해.</p>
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
<h2>🔹 <strong>2. <code inline="">cout</code> / <code inline="">cin</code> vs <code inline="">printf</code> / <code inline="">scanf</code></strong></h2>
<p>C++에서는 <code inline="">cout</code>과 <code inline="">cin</code>을 사용하여 입력과 출력을 처리할 수 있어.</p>
<pre><code class="language-c">// C 스타일 입출력
#include &lt;stdio.h&gt;

int main() {
    int x;
    printf("Enter a number: ");
    scanf("%d", &amp;x);
    printf("You entered: %d\n", x);
}
</code></pre>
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
<hr>
<h2>🔹 <strong>4. 함수 오버로딩 지원</strong></h2>
<p>C++에서는 같은 이름의 함수를 여러 개 정의할 수 있지만, C에서는 불가능해.</p>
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
<p>C++에서는 <code inline="">namespace</code>를 사용하여 변수나 함수 이름 충돌을 방지할 수 있어. C에는 이 기능이 없어.</p>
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


<p>C는 절차 지향 언어이고, C++은 객체지향과 절차 지향을 모두 지원하는 언어라서 확장성이 더 높아. 하지만 C는 여전히 임베디드 시스템, OS 개발 등에 많이 사용돼! 어떤 용도로 사용할지에 따라 선택하면 돼 😊</p></body></html><!--EndFragment-->
</body>
</html>