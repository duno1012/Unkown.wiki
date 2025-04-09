### 1. **Getter와 Setter**
- **Getter**: 객체의 **멤버 변수** 값을 반환하는 함수.
- **Setter**: 객체의 **멤버 변수** 값을 설정하는 함수.

```cpp
class Point {
private:
    int x, y;

public:
    // Getter 함수
    int getX() const { return x; }
    int getY() const { return y; }

    // Setter 함수
    void setX(int val) { x = val; }
    void setY(int val) { y = val; }
};
```

### 2. **포인터와 참조**
- **포인터**: 객체의 **주소**를 저장하는 변수. `*`와 `&` 연산자를 사용하여 값을 접근하거나 주소를 다룬다.
- **참조**: 객체를 **별칭**으로 다루는 방법. 객체를 직접 사용하듯 다룰 수 있으며, `&` 연산자를 사용한다.


<html>
<body>
<!--StartFragment--><html><head></head><body>
<hr>
<h3>1. <strong>초기화</strong></h3>
<ul>
<li>
<p><strong>포인터</strong>는 객체의 주소를 저장하는 변수이다. 포인터는 초기화할 때 <code inline="">nullptr</code> 값을 가질 수 있으며, 이는 포인터가 어떤 객체도 가리키지 않음을 의미한다.</p>
</li>
<li>
<p><strong>참조</strong>는 반드시 객체에 초기화되어야 한다. 참조는 한 번 객체에 바인딩되면, 다른 객체를 참조할 수 없으며, 변경이 불가능하다.</p>
</li>
</ul>
<h3>2. <strong>null 값</strong></h3>
<ul>
<li>
<p><strong>포인터</strong>는 <code inline="">nullptr</code> 값을 가질 수 있다. 이를 통해 포인터가 어떤 객체도 가리키지 않음을 명시할 수 있다.</p>
</li>
<li>
<p><strong>참조</strong>는 <code inline="">nullptr</code>을 가질 수 없다. 참조는 항상 유효한 객체를 참조해야 하며, 참조가 <code inline="">nullptr</code>이 될 수 없다.</p>
</li>
</ul>
<h3>3. <strong>변경 가능성</strong></h3>
<ul>
<li>
<p><strong>포인터</strong>는 가리키는 주소를 변경할 수 있다. 즉, 포인터가 가리키는 객체를 변경하거나, 포인터가 다른 객체를 가리키도록 할 수 있다. 또한, 포인터가 가리키는 객체의 값을 변경할 수도 있다.</p>
</li>
<li>
<p><strong>참조</strong>는 한 번 바인딩된 객체를 변경할 수 있으나, 참조 자체를 다른 객체로 변경할 수는 없다. 참조는 초기화 후 고정된다.</p>
</li>
</ul>
<h3>4. <strong>주소 연산자</strong></h3>
<ul>
<li>
<p><strong>포인터</strong>는 <code inline="">&amp;</code> 연산자를 사용하여 객체의 주소를 얻을 수 있으며, <code inline="">*</code> 연산자를 사용하여 그 주소가 가리키는 값을 참조할 수 있다. 또한, 포인터는 <code inline="">-&gt;</code> 연산자를 사용하여 포인터가 가리키는 객체의 멤버에 접근할 수 있다.</p>
</li>
<li>
<p><strong>참조</strong>는 객체를 직접 다루는 방식으로, 주소 연산자를 사용할 필요 없이 객체처럼 취급된다. 참조를 통해 객체의 멤버에 접근할 때는 <code inline="">.</code> 연산자를 사용한다.</p>
</li>
</ul>
<h3>5. <strong>배열과의 차이</strong></h3>
<ul>
<li>
<p><strong>포인터</strong>는 배열 이름이 배열의 첫 번째 원소의 주소를 가리키므로, 배열을 포인터처럼 다룰 수 있다.</p>
</li>
<li>
<p><strong>참조</strong>는 배열을 참조로 다룰 수 있다. 배열을 참조할 때는 <code inline="">int(&amp;arr)[3]</code>과 같이 배열을 참조로 받을 수 있다.</p>
</li>
</ul>
<h3>6. <strong>성능</strong></h3>
<ul>
<li>
<p><strong>포인터</strong>는 메모리 주소를 직접 다루므로 상대적으로 더 복잡한 연산을 필요로 할 수 있다. 특히 동적 메모리 할당이나 객체의 주소를 조작할 때 주의가 필요하다.</p>
</li>
<li>
<p><strong>참조</strong>는 객체를 직접 참조하므로, 포인터보다 간단하고 효율적일 수 있다. 참조는 메모리 주소를 숨기기 때문에 코드가 더 직관적이고 성능이 더 우수할 수 있다.</p>
</li>
</ul>
<hr>
<h3>요약</h3>

항목 | 포인터 (Pointer) | 참조 (Reference)
-- | -- | --
초기화 | nullptr로 초기화할 수 있음 | 반드시 객체를 참조해야 함
null 값 | nullptr을 가질 수 있음 | nullptr을 가질 수 없음
변경 가능성 | 포인터와 가리키는 값을 변경 가능 | 한 번 참조된 객체 변경 불가
주소 연산자 | &, *, -> 사용 | . 연산자 사용
배열 | 배열을 포인터처럼 사용 | 배열을 참조로 사용
성능 | 상대적으로 복잡함 | 더 직관적이고 빠를 수 있음


<hr>
<p><strong>결론</strong>:</p>
<ul>
<li>
<p><strong>포인터</strong>는 메모리 주소를 다룰 수 있어 매우 유연하다. 따라서 동적 메모리 할당이나 배열을 다룰 때 유용하다.</p>
</li>
<li>
<p><strong>참조</strong>는 객체를 직접 다루는 방식으로, 코드가 간결하고 안전하다. 참조는 함수 매개변수나 객체의 값을 안전하게 전달하는 데 유리하다.</p>
</li>
</ul></body></html><!--EndFragment-->
</body>
</html>
```cpp
Point p1(10, 20);    // 객체 생성
Point* ptr = &p1;    // 포인터로 객체 주소 저장
Point& ref = p1;     // 참조로 객체에 대한 별칭

ptr->setX(30);       // 포인터로 접근
ref.setY(40);        // 참조로 접근
```

### 3. **`this` 포인터**
- **`this` 포인터**: 객체의 **주소**를 가리키는 포인터로, **멤버 함수 내에서 자동으로 제공**된다. `this`를 사용해 현재 객체의 멤버 변수나 함수에 접근할 수 있다.
- **`this`는 항상 해당 객체를 가리키며, 객체마다 고유한 `this` 포인터를 가진다.**

```cpp
class Point {
private:
    int x;

public:
    Point(int x) : x(x) {}

    void printX() {
        std::cout << "X: " << this->x << std::endl;  // `this` 포인터 사용
    }
};
```

---

### **핵심 요약**
- **Getter/Setter**: 객체의 멤버를 안전하게 읽고 쓰는 함수.
- **포인터**: 객체의 **주소**를 저장하여 동적으로 객체를 관리.
- **참조**: 객체의 **별칭**으로 사용하여, 객체를 직접 다루듯 처리.
- **`this` 포인터**: 멤버 함수에서 **자기 객체의 주소**를 가리키며, 객체마다 고유한 `this`를 가진다.

