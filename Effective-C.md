<html>
<head>
</head>

<body class="mceContentBody aui-theme-default wiki-content fullsize">
        <p>&nbsp;</p>         <h1>1. C++은 4개 하위 언어의 조합이다</h1><ol><li>C<ul><li>C++의 기본은 C</li><li>블록, 문장, 선행 처리자, 기본형 타입, 배열, 포인터 등..</li></ul></li><li>객체 지향 C++<ul><li>C++은 클래스를 쓰는 C</li><li>클래스(생성자, 소멸자), 캡슐화, 상속, 다형성, 가상 함수(동적 바인딩) 등 모두 객체 지향 개념에 속함</li></ul></li><li>템플릿 C++<ul><li>&quot;템플릿 코드 -&gt; c++ 코드&quot;로 c++ 코드가 컴파일 중에 생성되고 사용됨</li><li>이에 대한 상세 설명은 48번 항목에 서술</li><li>TMP &quot;템플릿 메타 프로그래밍&quot;</li></ul></li><li>STL<ul><li>Standard Template Library</li><li>컨테이너<ul><li>vector, map, queue, stack 등</li></ul></li><li>반복자<ul><li>iterator</li></ul></li><li>알고리즘<ul><li>sort, find, swap 등</li></ul></li><li>함수 객체<ul><li>plus, greater, less 등<ul><li><a href="http://www.tcpschool.com/cpp/cpp_algorithm_functor">http://www.tcpschool.com/cpp/cpp_algorithm_functor</a></li></ul></li><li><p>보통 함수의 인수로 전달될 때 사용 </p><table class="wysiwyg-macro" data-macro-name="code" data-macro-id="6b063a13-6349-4be2-ad7b-0d7f809983c2" data-macro-schema-version="1" style="background-image: url(/plugins/servlet/confluence/placeholder/macro-heading?definition=e2NvZGV9&amp;locale=en_GB&amp;version=2); background-repeat: no-repeat;" data-macro-body-type="PLAIN_TEXT"><tr><td class="wysiwyg-macro-body"><pre>vector&lt;int> vc = {20, 40, 10, 30}; // vector 객체의 선언 및 초기화
 
sort(vc.begin(), vc.end(), greater&lt;int>());
copy(vc.begin(), vc.end(), ostream_iterator&lt;int>(cout, " "));
cout &lt;&lt; endl;
 
sort(vc.begin(), vc.end(), less&lt;int>());
copy(vc.begin(), vc.end(), ostream_iterator&lt;int>(cout, " "));</pre></td></tr></table><p> </p><ul><li>sort의 greater, less</li></ul></li></ul></li><li>...등</li></ul></li></ol><h1>2. #define을 쓰려거든 const, enum, inline을 떠올리자</h1><ul><li><p>가급적 전처리문(선행처리자)보다 컴파일러를 더 가까이 하자 </p><table class="wysiwyg-macro" data-macro-name="info" data-macro-id="e2885355-210f-4829-81f9-0574819c8fcc" data-macro-schema-version="1" style="background-image: url(/plugins/servlet/confluence/placeholder/macro-heading?definition=e2luZm99&amp;locale=en_GB&amp;version=2); background-repeat: no-repeat;" data-macro-body-type="RICH_TEXT"><tr><td class="wysiwyg-macro-body"><ul><li>단순한 상수를 쓸 때는 #define보다는 const 객체 혹은 enum을 쓸 것</li><li>함수처럼 쓰이는 매크로를 만들려면 #define 매크로보다는 인라인 함수를 우선 생각해볼 것</li></ul></td></tr></table><p> </p><ul><li>그렇다고 #include같은 필수 요소나 #ifdef/#ifndef 같은 컴파일 조정 기능을 쓰지 말자는 얘기가 아님</li></ul></li><li><p>#define으로 선언된 코드는 전처리기가 심볼이름은 지우고 상수만 남긴다. </p><table class="wysiwyg-macro" data-macro-name="code" data-macro-id="01895cb4-e2b2-4bff-b895-967e5192c9f6" data-macro-schema-version="1" style="background-image: url(/plugins/servlet/confluence/placeholder/macro-heading?definition=e2NvZGV9&amp;locale=en_GB&amp;version=2); background-repeat: no-repeat;" data-macro-body-type="PLAIN_TEXT"><tr><td class="wysiwyg-macro-body"><pre>#define ASPECT_RATIO 1.653
const double ASPECT_RATIO = 1.653;</pre></td></tr></table><p> </p><ul><li>define 코드는 오류가 나면 메시지에 1.653이라고만 남겨진다</li><li>후자를 추천</li></ul></li><li><p>문자열 상수 사용 시 주의. 다음 처럼 쓸 것</p><table class="wysiwyg-macro" data-macro-name="code" data-macro-id="d1f9c43e-1704-499a-b374-7abb3d92a04f" data-macro-schema-version="1" style="background-image: url(/plugins/servlet/confluence/placeholder/macro-heading?definition=e2NvZGV9&amp;locale=en_GB&amp;version=2); background-repeat: no-repeat;" data-macro-body-type="PLAIN_TEXT"><tr><td class="wysiwyg-macro-body"><pre>const char * const authorName = "Scott Meyers";
const std::string authorName("Scott Meyers");</pre></td></tr></table><p> </p><ul><li>전자의 경우 포인터와 포인터 대상 모두에 const를 선언해야 함을 의미</li><li>그냥 string 객체를 쓰는 것이 대체로 나음</li></ul></li><li><p>매크로보다는 인라인 함수 </p><ul><li><p>다음처럼 그냥 봐선 이해하기 힘든 상황이 나타남 </p><table class="wysiwyg-macro" data-macro-name="code" data-macro-id="a1523db1-cf54-4cac-976b-4c192670be82" data-macro-schema-version="1" style="background-image: url(/plugins/servlet/confluence/placeholder/macro-heading?definition=e2NvZGV9&amp;locale=en_GB&amp;version=2); background-repeat: no-repeat;" data-macro-body-type="PLAIN_TEXT"><tr><td class="wysiwyg-macro-body"><pre>#define CALL_WITH_MAX(a, b) f((a) > (b) ? (a) : (b))

int a = 5, b = 0;
CALL_WITH_MAX(++a, b); // a가 더 크므로 a > b 시점에서 a = 6이 되고, (a) : (b) 에서 a가 호출되면서 a = 7 이 됨. 즉 ++a 가 두 번 이뤄짐
CALL_WITH_MAX(++a, b+10); // b가 더 크므로, a > b 시점에서 a = 6이 됨. (a) : (b)에서는 a가 호출되지 않아서 a = 6인 상태로 남음.</pre></td></tr></table></li><li><p>인라인 함수 템플릿을 활용해 볼 것 </p><table class="wysiwyg-macro" data-macro-name="code" data-macro-id="92e6d9ee-a89f-4774-bd9a-6ebfc055a3db" data-macro-schema-version="1" style="background-image: url(/plugins/servlet/confluence/placeholder/macro-heading?definition=e2NvZGV9&amp;locale=en_GB&amp;version=2); background-repeat: no-repeat;" data-macro-body-type="PLAIN_TEXT"><tr><td class="wysiwyg-macro-body"><pre>template&lt;typename T>
inline void callWithMax(const T&amp; a, const T&amp; b) {
	f(a > b ? a : b);
}</pre></td></tr></table></li></ul></li></ul><h1>3. 낌새만 보이면 const를 들이대자</h1><ul><li><p>const를 붙이면 컴파일러가 오류를 잡기 쉬워짐</p><ul><li>const는 어떤 객체에도 붙을 수 있다</li><li>함수 인자, return에도 붙을 수 있다</li><li>멤버 함수에도 붙을 수 있다</li></ul></li><li>컴파일러는 비트수준 상수성, 개발자는 논리적 상수성<ul><li>비트수준 상수성<ul><li>어떤 멤버 함수가 그 객체의 어떤 데이터 멤버도 건드리지 않아야(static 제외) 그 멤버 함수가 const<ul><li>그 객체를 구성하는 비트 중 어떤 것도 바꾸지 않아야 const라는 의미</li></ul></li><li><p>그러나 다음과 같은 코드에서 회피됨 </p><table class="wysiwyg-macro" data-macro-name="code" data-macro-id="037370fc-51b2-4749-8fb9-d61d0e69a821" data-macro-schema-version="1" style="background-image: url(/plugins/servlet/confluence/placeholder/macro-heading?definition=e2NvZGV9&amp;locale=en_GB&amp;version=2); background-repeat: no-repeat;" data-macro-body-type="PLAIN_TEXT"><tr><td class="wysiwyg-macro-body"><pre>class CTextBlock {
public:
	...
	char&amp; operator[] (std::size_t position) const {
		return pText[position];
	}
 
private:
	char *pText;
}</pre></td></tr></table></li><li><p>다음처럼 호출 시 값이 const 임에도 값이 바뀜</p><table class="wysiwyg-macro" data-macro-name="code" data-macro-id="f0d95c0e-b8bf-4f91-8d2e-4ef8dfe53fa5" data-macro-schema-version="1" style="background-image: url(/plugins/servlet/confluence/placeholder/macro-heading?definition=e2NvZGV9&amp;locale=en_GB&amp;version=2); background-repeat: no-repeat;" data-macro-body-type="PLAIN_TEXT"><tr><td class="wysiwyg-macro-body"><pre>const CTextBlock cctb("Hello");
char *pc = &amp; cctb[0];
*pc = 'J'; // cctb 는 "Jello"가 됨</pre></td></tr></table></li></ul></li><li>논리적 상수성<ul><li>위 비트수준 상수성을 보완하기 위한 방법</li><li><p>방어처리를 mutable을 활용해 구현 </p><table class="wysiwyg-macro" data-macro-name="code" data-macro-id="2a13f37e-2a0e-41ad-be8c-ea5723c1f25e" data-macro-schema-version="1" style="background-image: url(/plugins/servlet/confluence/placeholder/macro-heading?definition=e2NvZGV9&amp;locale=en_GB&amp;version=2); background-repeat: no-repeat;" data-macro-body-type="PLAIN_TEXT"><tr><td class="wysiwyg-macro-body"><pre>class CTextBlock {
public:
	...
	std::size_t length() const;
private:
	char *pText;
	mutable std::size_t textlength;
	mutable bool lengthIsValid;
};
 
std::size_t CTextBlock::length() const {
	if(!lengthIsValid) {
		textLength = std::strlen(pText);
		lengthIsValid = true;
	}
	return textlength;
}</pre></td></tr></table></li></ul></li></ul></li><li>상수 멤버 및 비상수 멤버함수가 기능적으로 동일하게 구현되어 있다면, 코드 중복을 피하는 것이 좋다.<ul><li><p>이 때는 비상수 버전이 상수 버전을 호출해 사용하도록 구현할 것 </p><table class="wysiwyg-macro" data-macro-name="code" data-macro-id="f2f461e6-88cb-4e54-9a46-5a5a0e79c8f2" data-macro-schema-version="1" style="background-image: url(/plugins/servlet/confluence/placeholder/macro-heading?definition=e2NvZGV9&amp;locale=en_GB&amp;version=2); background-repeat: no-repeat;" data-macro-body-type="PLAIN_TEXT"><tr><td class="wysiwyg-macro-body"><pre>class TextBlock {
public:
	...
	const char&amp; operator[] (std::size_t position) const {
		...
		return text[postion];
	}
	char&amp; operator[] (std::size_t position) {
		return const_cast&lt;char&amp;&gt; (
			static_cast&lt;const TextBlock&amp;&gt;(*this)[position]
			);
	}
}</pre></td></tr></table><p> </p><ul><li>코드 중복을 피하기 위해 형변환을 두 번이나 하고 있는 못생긴 코드지만, 위 기법 자체는 알아둘 것</li></ul></li></ul></li></ul><h1>4. 객체를 사용하기 전에 반드시 초기화할 것</h1><ul><li><p>기본 타입 객체는 직접 손으로 초기화</p></li><li>생성자는 멤버 초기화 리스트를 사용할 것</li><li>비지역 정적 객체들의 초기화 순서 문제는 피할 것(=&gt; 싱글톤 패턴 사용해 회피 가능)</li></ul><h3>C++의 객체(변수) 초기화가 되는 기준은 명확하지만, 그 규칙이 다소 복잡 =&gt; 모든 객체는 항상 직접 초기화 시키자</h3><ul><li><p>대입과 초기화를 구분할 것 </p><table class="wysiwyg-macro" data-macro-name="code" data-macro-id="3758c0eb-4b0c-4c4a-8989-7835bd785b5d" data-macro-schema-version="1" style="background-image: url(/plugins/servlet/confluence/placeholder/macro-heading?definition=e2NvZGV9&amp;locale=en_GB&amp;version=2); background-repeat: no-repeat;" data-macro-body-type="PLAIN_TEXT"><tr><td class="wysiwyg-macro-body"><pre>class PhoneNumber{...};
class ABEntry {
public:
ABEntry::ABEntry(const std::string&amp; name, const std::string&amp; address, const std::list&lt;PhoneNumber>&amp; phones);
private:
	std::string&amp; name;
	std::string&amp; address;
	std::list&lt;PhoneNumber>&amp; phones;
	int numTimesConsulted;
};
ABEntry::ABEntry(const std::string&amp; name, const std::string&amp; address, const std::list&lt;PhoneNumber>&amp; phones) {
	theName = name;
	theAddress = address;
	thePhones = phones;
	numTimesConsulted = 0;
}</pre></td></tr></table><p> </p><ul><li>생성자에서 해당 변수들이 초기화되고 있는 것처럼 보이지만, 사실은 대입이다</li><li>ABEntry() 생성자가 호출되기 전에, name, address, phones의 생성자가 이미 호출되어 초기화된 상태. numTimesConsulted도 초기화 여부를 보장 못함.</li></ul></li><li><p><strong>멤버초기화리스트</strong> 사용 시,</p><table class="wysiwyg-macro" data-macro-name="code" data-macro-id="164bb720-ac9e-44a6-b35d-1cd6f26c1499" data-macro-schema-version="1" style="background-image: url(/plugins/servlet/confluence/placeholder/macro-heading?definition=e2NvZGV9&amp;locale=en_GB&amp;version=2); background-repeat: no-repeat;" data-macro-body-type="PLAIN_TEXT"><tr><td class="wysiwyg-macro-body"><pre>ABEntry::ABEntry(const std::string&amp; name, const std::string&amp; address, const std::list&lt;PhoneNumber>&amp; phones)
:theName(name), theAddress(address), thePhones(phones), numTimesConsulted(0)
{}</pre></td></tr></table><p> </p><ul><li>결과는 동일</li><li>그러나 이전의 대입의 경우, 그 전의 초기화 과정이 의미 없는 과정이었으나,</li><li>위 멤버 초기화 리스트 사용 시에는, 인자가 초기화 과정에 인자로써 사용되며 대입과정은 없으므로 훨씬 효율적.</li></ul></li></ul><p> </p><h3>비지역 정적 객체들의 초기화 순서 문제</h3><ul><li><p>다음 코드 참조 </p><ul><li><p>FileSystem 클래스 </p><table class="wysiwyg-macro" data-macro-name="code" data-macro-id="e0d7ab5a-5691-418d-b4ba-3e5650f63595" data-macro-schema-version="1" style="background-image: url(/plugins/servlet/confluence/placeholder/macro-heading?definition=e2NvZGV9&amp;locale=en_GB&amp;version=2); background-repeat: no-repeat;" data-macro-body-type="PLAIN_TEXT"><tr><td class="wysiwyg-macro-body"><pre>class FileSystem {
public:
	...
	std::size_t numDisks() const;
	...
};
extern FileSystem tfs;</pre></td></tr></table><p> </p><ul><li>tfs는 외부 전역 변수를 가져와 초기화될 것</li></ul></li><li><p>Directory 클래스 : 위 FileSystem 클래스를 사용하는 입장</p><table class="wysiwyg-macro" data-macro-name="code" data-macro-id="6529d610-70c3-4135-9b3f-cece25cbdc95" data-macro-schema-version="1" style="background-image: url(/plugins/servlet/confluence/placeholder/macro-heading?definition=e2NvZGV9&amp;locale=en_GB&amp;version=2); background-repeat: no-repeat;" data-macro-body-type="PLAIN_TEXT"><tr><td class="wysiwyg-macro-body"><pre>class Directory {
public:
	Directory( params );
	...
};
 
Directory::Directory( params ) {
	...
	std::size_t disks = tfs.numDisks();
}</pre></td></tr></table><ul><li><p>그리고 다음처럼 사용하려고 한다면 </p><table class="wysiwyg-macro" data-macro-name="code" data-macro-id="d299a132-9464-4640-84e5-cf6ed6cae8c2" data-macro-schema-version="1" style="background-image: url(/plugins/servlet/confluence/placeholder/macro-heading?definition=e2NvZGV9&amp;locale=en_GB&amp;version=2); background-repeat: no-repeat;" data-macro-body-type="PLAIN_TEXT"><tr><td class="wysiwyg-macro-body"><pre>Directory tempDir( params );</pre></td></tr></table><p> </p><ul><li>이 때에 tfs는 초기화 되어 있는 상태인가?<ul><li>알 수 없다.</li></ul></li></ul></li></ul></li></ul></li><li>싱글톤 패턴 적용<ul><li>비지역 정적 객체를 하나씩 맡는 함수를 준비하고, 이 안에 각 객체를 넣는다.</li><li>함수 속에서 이것을 정적 객체로 선언하고, 해당 함수에서는 이에대한 참조자를 반환시킨다</li><li>즉, &quot;비지역 정적 객체&quot;를 &quot;지역 정적 객체&quot;로 바꾼다<ul><li>지역 정적 객체는 함수 호출 중에 그 객체의 정의에 최초로 접근했을 때 초기화된다.</li></ul></li><li><p>적용 결과 코드 예시 </p><table class="wysiwyg-macro" data-macro-name="code" data-macro-id="0894a265-9681-475f-b126-763a104e0a6e" data-macro-schema-version="1" style="background-image: url(/plugins/servlet/confluence/placeholder/macro-heading?definition=e2NvZGV9&amp;locale=en_GB&amp;version=2); background-repeat: no-repeat;" data-macro-body-type="PLAIN_TEXT"><tr><td class="wysiwyg-macro-body"><pre>class FileSystem { ... };
FileSystem&amp; tfs() {
	static FileSystem fs;
	return fs;
}
 
class Directory { ... };
Directory::Directory( params ) {
	...

	std::size_t disks = tfs().numDisks(); // tfs -> tfs()... Directory는 달라진게 거의 없다
}
 
Directory&amp; tempDir() {
	static Directory td;
	return td;
}</pre></td></tr></table><p> </p><ul><li>위처럼 기존에 비지역 정적 객체였던 tfs를 지역 정적 객체화 시켰다.</li><li>기존과 용법이 거의 동일한 것은 함수는 기본적으로 extern이라서 &quot;tfs&quot;, &quot;tfs()&quot;는 사용에 있어서는 다를게 없기 때문</li></ul></li></ul></li></ul><h1>5. 컴파일러가 기본적으로 생성하는 복사 생성자, 복사 대입 연산자, 소멸자, 생성자</h1><h3>개발자가 클래스 안에 직접 선언하지 않으면 컴파일러가 public, inline 형태의 기본적인 함수들을 생성</h3><ul><li><p>만약 이렇다면 </p><table class="wysiwyg-macro" data-macro-name="code" data-macro-id="93968c4b-bbd0-4592-85b2-0ddb280ed0aa" data-macro-parameters="language=cpp|linenumbers=true" data-macro-schema-version="1" style="background-image: url(/plugins/servlet/confluence/placeholder/macro-heading?definition=e2NvZGU6bGFuZ3VhZ2U9Y3BwfGxpbmVudW1iZXJzPXRydWV9&amp;locale=en_GB&amp;version=2); background-repeat: no-repeat;" data-macro-body-type="PLAIN_TEXT"><tr><td class="wysiwyg-macro-body"><pre>class Empty { };</pre></td></tr></table></li><li><p>이것과 마찬가지인 상태 </p><table class="wysiwyg-macro" data-macro-name="code" data-macro-id="3c898684-eb6a-465f-9312-538c6eb3cd40" data-macro-parameters="language=cpp|linenumbers=true" data-macro-schema-version="1" style="background-image: url(/plugins/servlet/confluence/placeholder/macro-heading?definition=e2NvZGU6bGFuZ3VhZ2U9Y3BwfGxpbmVudW1iZXJzPXRydWV9&amp;locale=en_GB&amp;version=2); background-repeat: no-repeat;" data-macro-body-type="PLAIN_TEXT"><tr><td class="wysiwyg-macro-body"><pre>class Empty {
public :
	Empty() {...}	// 기본 생성자
	Empty(const Empty&amp; rhs) {...}	// 복사 생성자
	~Empty() {...}	// 소멸자
	Empty&amp; operator=(const Empty&amp; rhs) { ...}// 복사 대입 연산자
 
};</pre></td></tr></table></li><li>위 기본 함수들이 생성되는 조건은 다음과 같다 </li><li><table class="wysiwyg-macro" data-macro-name="code" data-macro-id="5b10a998-4974-445a-9ec2-28218df5a52b" data-macro-parameters="language=cpp|linenumbers=true" data-macro-schema-version="1" style="background-image: url(/plugins/servlet/confluence/placeholder/macro-heading?definition=e2NvZGU6bGFuZ3VhZ2U9Y3BwfGxpbmVudW1iZXJzPXRydWV9&amp;locale=en_GB&amp;version=2); background-repeat: no-repeat;" data-macro-body-type="PLAIN_TEXT"><tr><td class="wysiwyg-macro-body"><pre>Empty e1; // 기본 생성자, 소멸자
 
Empty e2(e1); // 복사 생성자
 
e2 = e1; // 복사 대입 연산자</pre></td></tr></table><p> </p><ul><li>위와 같은 코드가 있다면, 컴파일러가 자동으로 각기 기본형의 함수를 만들어 놓는다.</li></ul></li></ul><h3>사용자가 정의해주지 않으면 각 함수들이 기본형으로 생성되는 이유</h3><ul><li>기본 생성자, 소멸자<ul><li>컴파일러에게 &quot;배후의 코드&quot;를 깔 수 있는 자리를 마련하는 것<ul><li>책에는 위와같이 적혀있는데..나름대로 해석해보자면</li><li>기본적으로 생성자와 소멸자가 있어야만 객체를 만들어 클래스의 다른 함수들을 사용할 수 있다는 말을 하고 싶은 것 같다</li><li>만약 생성자, 소멸자가 없는 클래스를 상상해보면, 그냥 멤버 변수들의 나열에 불과하고 그나마도 실제로 사용을 못할 것이므로</li></ul></li></ul></li><li>복사 생성자, 복사 대입 연산자<ul><li>원본 객체의 비정적 데이터를 사본 객체로 복사하는 역할</li><li>아주 기본적인 동작이므로 자동으로 만들어주는 것을 약속해놓은 것</li></ul></li></ul><h3> 복사 대입연잔자가 생성되는 조건은 코드가 적법(legal)하고 이치에 닿아야만(reasonable)해야 한다.</h3><ul><li><p><strong>legal, reasonable 하지 않으면 컴파일러는 복사대입연산자(operator=)의 자동생성을 거부한다<strong>(그냥 기본 함수를 안만들어주는 것이 아니고 컴파일 자체를 거부)</strong></strong></p><ul><li><p>거부되는 예시 </p><table class="wysiwyg-macro" data-macro-name="code" data-macro-id="8a409a26-f577-4dac-856e-5aeb04a1c527" data-macro-parameters="language=cpp|linenumbers=true" data-macro-schema-version="1" style="background-image: url(/plugins/servlet/confluence/placeholder/macro-heading?definition=e2NvZGU6bGFuZ3VhZ2U9Y3BwfGxpbmVudW1iZXJzPXRydWV9&amp;locale=en_GB&amp;version=2); background-repeat: no-repeat;" data-macro-body-type="PLAIN_TEXT"><tr><td class="wysiwyg-macro-body"><pre>template&lt;class T>
class NamedObject {
public:
    // 이 생성자의 인자 name은  이제 상수 타입의 name을 취하지 않습니다. nameValue가
    // 비상수 string의 참조자가 되었기 때문입니다. 참조할 string을 가져야 하기 
    // 때문에 char*는 없애 버렸습니다.
	NamedObject(std::string&amp; name, const T&amp; value);
	...
								// "operator="가 선언되지 않았으므로, 자동 생성되길 기대
private:
	std::string&amp; nameValue;		// 참조자 멤버
	const T objectValue;		// 상수 멤버
};</pre></td></tr></table></li><li><p>위 클래스를 다음과 같이 사용하는 상황이라면 </p><table class="wysiwyg-macro" data-macro-name="code" data-macro-id="18ab162a-94e5-45b5-b15b-52c3d89bf3b8" data-macro-parameters="language=cpp|linenumbers=true" data-macro-schema-version="1" style="background-image: url(/plugins/servlet/confluence/placeholder/macro-heading?definition=e2NvZGU6bGFuZ3VhZ2U9Y3BwfGxpbmVudW1iZXJzPXRydWV9&amp;locale=en_GB&amp;version=2); background-repeat: no-repeat;" data-macro-body-type="PLAIN_TEXT"><tr><td class="wysiwyg-macro-body"><pre>std::string newDog("Persephone");
std::string oldDog("Satch");
 
NamedObject&lt;int> p(newDog, 2);
 
NamedObject&lt;int> s(oldDog, 36);
 
p = s; // 복사대입연산자가 동작했을때, p에서 일어나야 할 일은?</pre></td></tr></table><p> </p><ul><li>사용자의 의도는 다음 둘 중 하나일 것<ul><li>p.nameValue가 s.nameValue를 가리켜야 한다<ul><li>이것은 불가능</li><li>참조자는 원래 자신이 참조하는 것과 다른 객체를 참조할 수 없다</li></ul></li><li>p.nameValue가 참조하는 string 객체, newDog 자체가 oldDog로 바뀌어야 한다<ul><li>이렇게 만드는 것이 불가능하지는 않음</li><li>그러나 newDog의 포인터나 참조자를 가진 다른 모든 객체들에 영향을 미친다</li><li>p = s; 만 했지만, 실제로는 p' = s, p'' = s, p''' = s 의 영향을 미치게 되는 것</li><li>이런 동작을 기본 복사 대입 연산자가 수행한다는 것은 말이 안된다.</li></ul></li></ul></li><li>따라서 위 상황에서 컴파일러는 복사대입연산자를 기본 생성하지 않고 컴파일 거부를 한다.<ul><li>참조자를 데이터 멤버로 갖고있는 클래스에 대입 연산을 하려면, 사용자가 직접 복사 대입 연산자를 정의해야만 한다</li></ul></li><li>추가로, 다음 경우에도 컴파일을 거부하므로 사용자가 복사대입연산자를 정의해주어야 한다<ul><li>데이터가 상수 객체인 경우<ul><li>상수 멤버를 수정하는 것은 문법에 어긋나기 때문</li></ul></li><li>기본 클래스에서 복사 대입 연산자를 private로 선언했다면, 파생 클래스는 암시적 복사 대입 연산자를 가질 수 없다</li></ul></li></ul></li></ul></li></ul><h1>6. 컴파일러가 만들어낸 함수가 필요 없으면 확실히 이들의 사용을 금해버리자</h1><h3>객체가 유일하도록 클래스에서 복사를 막고 싶다면?</h3><ul><li><p>다음과 같은 코드가 컴파일 되지 않도록 하고 싶다면? </p><table class="wysiwyg-macro" data-macro-name="code" data-macro-id="73b126ca-3e7a-4909-9991-1feb5d9afcad" data-macro-parameters="language=cpp|linenumbers=true" data-macro-schema-version="1" style="background-image: url(/plugins/servlet/confluence/placeholder/macro-heading?definition=e2NvZGU6bGFuZ3VhZ2U9Y3BwfGxpbmVudW1iZXJzPXRydWV9&amp;locale=en_GB&amp;version=2); background-repeat: no-repeat;" data-macro-body-type="PLAIN_TEXT"><tr><td class="wysiwyg-macro-body"><pre>HomeForSale h1;
HomeForSale h2;
 
HomeForSale h3(h1); // h1을 h3로 복사하는 동작. 사용자가 정의하지 않아도, 기본 복사 생성자가 동작할 것
h1 = h2;            // h2를 h1으로 복사하는 동작. 역시 사용자가 정의하지 않아도, 기본 복사 대입 연산자가 동작</pre></td></tr></table><p> </p><ul><li><p>기본 복사 생성자, 기본 복사 대입 연산자가 동작하여 복사를 수행</p></li></ul></li><li>기본 복사 생성자, 기본 복사 대입 연산자의 생성을 막으려면?<ul><li>복사 생성자, 복사 대입 연산자를 private로 정의?<ul><li>객체 외부에서는 사용 불가능할 것</li><li>그러나...<ul><li>class 내부에서는 여전히 사용 가능</li><li>friend 함수도 호출 가능</li></ul></li></ul></li><li><strong>private에 선언만 하고 정의하지 않는다</strong><ul><li><p>다음 코드 참고 </p><table class="wysiwyg-macro" data-macro-name="code" data-macro-id="b93185b5-7fa5-4d98-a639-1ce05adc5aca" data-macro-schema-version="1" style="background-image: url(/plugins/servlet/confluence/placeholder/macro-heading?definition=e2NvZGV9&amp;locale=en_GB&amp;version=2); background-repeat: no-repeat;" data-macro-body-type="PLAIN_TEXT"><tr><td class="wysiwyg-macro-body"><pre>class HomeForSale {
public:
    ...
 
private:
    ...
    HomeForSale(const HomeForSale&amp;); // 선언만 있고, 동작에 필요한 구현부가 정의되어 있지 않음
    HomeForSale&amp; operator=(const HomeForSale&amp;);
};</pre></td></tr></table></li><li>private에 선언되어 있으므로, 밖에서 사용하려고 하면, 컴파일러 오류 발생</li><li>멤버 함수나 프렌드 함수에서 사용하려고 하면, 링크 시점에 오류 발생<ul><li>그런데 링크 시점이 아니고 컴파일 시점에 오류가 발생하도록 할 수도 있다</li></ul></li></ul></li></ul></li></ul><h3>복사를 막는 용도의 기본 클래스</h3><ul><li><p>복사를 막는 전용의 기본 클래스 </p><table class="wysiwyg-macro" data-macro-name="code" data-macro-id="b5f9f4f2-76dd-4b75-b637-f0107c52f03e" data-macro-schema-version="1" style="background-image: url(/plugins/servlet/confluence/placeholder/macro-heading?definition=e2NvZGV9&amp;locale=en_GB&amp;version=2); background-repeat: no-repeat;" data-macro-body-type="PLAIN_TEXT"><tr><td class="wysiwyg-macro-body"><pre>class Uncopyable {
protected:
    Uncopyable() { }    // 생성자, 소멸자는 허용
    ~Uncopyable() { }
 
private:
    Uncopyable(const Uncopyable&amp;);  // 복사 방지
    Uncopyable&amp; operator= (const Uncopyable&amp;);
}</pre></td></tr></table></li><li><p>복사를 막는 클래스를 파생 클래스에서 사용 </p><table class="wysiwyg-macro" data-macro-name="code" data-macro-id="7934d905-b3c8-4fe9-86af-a09581ee78d4" data-macro-schema-version="1" style="background-image: url(/plugins/servlet/confluence/placeholder/macro-heading?definition=e2NvZGV9&amp;locale=en_GB&amp;version=2); background-repeat: no-repeat;" data-macro-body-type="PLAIN_TEXT"><tr><td class="wysiwyg-macro-body"><pre>class HomeForSale: private Uncopyable {
...
};</pre></td></tr></table><p> </p><ul><li>이제 HomeForSale 클래스에서는 복사 생성자, 복사 대입 연산자가 생성되지 않는다</li></ul></li><li>위 클래스와 동일한 용도의 클래스가 Boost에도 존재하므로, 그것을 사용해도 된다<ul><li>&quot;noncopyable&quot; 참고</li></ul></li><li>단, 위 기법은 다음과 같이 기술적으로 미묘한 부분이 있으므로 유의<ul><li>(32, 39 챕터 참고) uncopyable의 상속은 public일 필요 없음</li><li>(7 챕터 참고) uncopyable의 소멸자는 가상 소멸자가 아니어도 됨</li><li>(39 챕터 참고) 공백 기본클래스 최적화 기법 사용 가능할 수도?<ul><li>(40챕터 참고) 단, 이 기법 사용하면 다중 상속으로 갈 수도 있음</li><li>(다시 39챕터 참고) 다중 상속 시에는 공백 기본 클래스 최적화 기법이 안될 수 있음</li></ul></li></ul></li></ul><h1>7. 다형성을 가진 기본 클래스에서는 소멸자를 반드시 가상 소멸자로 선언하자</h1><p>※ 가상함수의 개념은 다음 글 참고 : <a href="https://coding-factory.tistory.com/699">https://coding-factory.tistory.com/699</a></p><p>※ 추가로 알아두면 좋을 내용 : 순수 가상함수일 경우 자식 클래스에서 구현 안하면 컴파일 실패(<a href="https://gloomystudy.tistory.com/41">https://gloomystudy.tistory.com/41</a>)</p><h3>다형성을 가진 기본 클래스에는 반드시 가상 소멸자를 선언</h3><ul><li><p>기본 클래스의 소멸자가 가상이 아닌 경우, 파생 클래스의 객체를 기본 클래스의 포인터에 담아 소멸(delete)시킬 때, <strong>기본 클래스의 소멸자만 호출</strong>되어 자원이 누출될 수도 있음</p><ul><li>즉, 파생+기본 형태의 객체에서 기본 객체만 삭제되고, 파생 객체는 갈 곳을 잃어 버린다</li></ul></li><li><p>예시 </p><table class="wysiwyg-macro" data-macro-name="code" data-macro-id="d251065e-0213-4f57-8c45-58c698f515a9" data-macro-schema-version="1" style="background-image: url(/plugins/servlet/confluence/placeholder/macro-heading?definition=e2NvZGV9&amp;locale=en_GB&amp;version=2); background-repeat: no-repeat;" data-macro-body-type="PLAIN_TEXT"><tr><td class="wysiwyg-macro-body"><pre>// 추상 클래스로 쓰고 싶은데 마땅한 순수 가상함수가 없을 때,소멸자를 순수 가상함수로 선언
class AMOV {  // Abstract w/o Virtuals
public:
    virtual ~AMOV() = 0; // 순수 가상 소멸자 선언
};
AMOV::~AMOV() {}  // 정의하지 않으면 링크에러.

class Example : public AMOV {
};</pre></td></tr></table></li></ul><p> </p><p>그러나...다음을 유의</p><h3>기본 클래스로 설계되지 않았거나 다형성을 갖도록 설계되지 않은 클래스에는 가상 소멸자를 선언하지 말아야 한다</h3><ul><li><p>클래스에 가상 함수가 포함되는 순간 객체에 가상 함수 테이블(vptr)을 포함하게 되어 크기가 커지기 때문</p><ul><li>호환성과 이식성에 문제</li></ul></li></ul><h3>주의사항</h3><ul><li>std::string은 비가상 소멸자를 가지고 있으므로 이것의 파생 클래스를 만들지 말 것</li><li>std 컨테이너 타입 (vector list set 등) 모두가 비가상 소멸자를 가짐</li></ul><p> </p><h1>8. 예외가 소멸자를 떠나지 못하도록 붙들어 놓자</h1><h3>소멸자에서는 예외가 빠져나가면 안된다.</h3><ul><li><p>만약 소멸자 안에서 호출된 함수가 예외를 던질 가능성이 있다면, 어떤 예외든지 소멸자에서 모두 받아낸 후에 삼켜 버리든지 프로그램을 끝내든지 해야 합니다.</p><ul><li>왜?</li><li>발생한 예외를 처리하기 위해 스택 되감기를 하는 도중에, 소멸자에서 또 다른 예외가 발생하면?<ul><li>프로그램이 강제 종료되거나, 정의되지 않은 동작 발생</li></ul></li></ul></li><li>위 문제에 대한 임시 대책<ul><li><p>프로그램 종료 </p><table class="wysiwyg-macro" data-macro-name="code" data-macro-id="f4250656-1c20-4629-9847-2aab31f63b08" data-macro-schema-version="1" style="background-image: url(/plugins/servlet/confluence/placeholder/macro-heading?definition=e2NvZGV9&amp;locale=en_GB&amp;version=2); background-repeat: no-repeat;" data-macro-body-type="PLAIN_TEXT"><tr><td class="wysiwyg-macro-body"><pre>DBConn::~DBConn(void)
{
    try { db.close(); }
    catch (...) {
        close 호출이 실패했다는 로그를 작성;
        std::abort();
    }
}</pre></td></tr></table><p> </p><ul><li>예외 때문에 어차피 프로그램 실행을 계속할 수 없는 상황이라면, 괜찮은 선택</li></ul></li><li><p>예외 삼키기 </p><table class="wysiwyg-macro" data-macro-name="code" data-macro-id="6b78ac66-025f-4753-a681-fed8554b30e2" data-macro-schema-version="1" style="background-image: url(/plugins/servlet/confluence/placeholder/macro-heading?definition=e2NvZGV9&amp;locale=en_GB&amp;version=2); background-repeat: no-repeat;" data-macro-body-type="PLAIN_TEXT"><tr><td class="wysiwyg-macro-body"><pre>DBConn::~DBConn(void)
{
    try { db.close(); }
    catch (...) {
        close 호출이 실패했다는 로그를 작성;
    }
}</pre></td></tr></table><p> </p><ul><li>대부분의 경우 좋은 선택이 아님<ul><li>무엇이 잘못됐는지 알려주는 정보가 묻히기 때문</li></ul></li><li>그러나 이 예외를 무시한 뒤 프로그램을 신뢰성 있게 계속 실행할 수 있다면, 나쁘지 않은 선택</li></ul></li></ul></li></ul><h3>어떤 클래스의 연산이 진행되다가 던진 예외에 대해 사용자가 반응해야 할 필요가 있다면, 해당 연산을 제공하는 함수는 반드시 보통의 함수(즉, 소멸자가 아닌 함수)이어야 합니다.</h3><ul style="list-style-type: square;"><li><p>사용자에게 소멸자가 아닌 자원 소멸 함수, &quot;Close()&quot;를 제공하여 안전장치 추가 </p><table class="wysiwyg-macro" data-macro-name="code" data-macro-id="353af1ac-301c-478a-ae5c-5a0b2b8999d7" data-macro-schema-version="1" style="background-image: url(/plugins/servlet/confluence/placeholder/macro-heading?definition=e2NvZGV9&amp;locale=en_GB&amp;version=2); background-repeat: no-repeat;" data-macro-body-type="PLAIN_TEXT"><tr><td class="wysiwyg-macro-body"><pre>class DBConn {
public:
    ...
    
    void close(void) {            // 사용자 호출을 배려해서 새로 만든 함수
        db.close();
        closed = true;
    }
    
    ~DBConn(void) {
        if (!closed)
            try {                // 사용자가 연결을 안 닫았으면
                db.close();        // 여기서 닫기
            }
            catch (...) {        // 연결을 닫다가 실패하면,
                close 호출이 실패했다는 로그를 작성;
                ...                // 실패를 알린 후에 실행을 끝내거나 예외를 삼키기
            }
    }
    
private:
    DBConn db;
    bool closed;
};</pre></td></tr></table></li></ul><h3>자원관리 클래스를 사용해볼 것</h3><ul style="list-style-type: square;"><li>이에 대해선 3장 참고</li></ul><p> </p><h1>9. 객체 생성 및 소멸 과정 중에는 절대로 가상 함수를 호출하지 말자</h1><h3>생성자 혹은 소멸자 안에서 가상 함수를 호출하지 마세요. 가상 함수라고 해도, 지금 실행중인 생성자나 소멸자에 해당되는 클래스의 파생 클래스 쪽으로는 내려가지 않으니까요.</h3><ul><li><p>파생클래스의 생성/소멸 과정은...</p><ul><li>생성<ul><li>기본 클래스 -&gt; 파생클래스 순</li></ul></li><li>소멸<ul><li>파생 클래스 -&gt; 기본 클래스 순</li></ul></li><li><p>기본 클래스의 생성자 마지막에 선언된 가상 함수 호출은 절대 파생 클래스 쪽으로 전파되어 호출되지 않는다</p><ul><li><p>기본 클래스의 생성자 호출 중에는 파생 클래스의 데이터 멤버가 초기화된 상태가 아니기 때문</p></li><li>따라서 <strong>이 시점에 가상함수를 호출해서는 안된다</strong></li></ul></li></ul></li><li>만약 기본 생성자에서 파생 클래스의 정보가 반드시 필요하다면,<ul><li><p>다음 코드 예시 참조 </p><table class="wysiwyg-macro" data-macro-name="code" data-macro-id="b6d0074c-a799-4742-b5e2-cf4bf9673407" data-macro-schema-version="1" style="background-image: url(/plugins/servlet/confluence/placeholder/macro-heading?definition=e2NvZGV9&amp;locale=en_GB&amp;version=2); background-repeat: no-repeat;" data-macro-body-type="PLAIN_TEXT"><tr><td class="wysiwyg-macro-body"><pre>class Transaction {
public:
	explicit Transaction(const std::string&amp; logInfo);
	void logTransaction(const std::string&amp; logInfo) const; // 비가상 함수 임에 주목
	...
};

Transaction::Transaction(const std::string&amp; logInfo) {
	logTransactio(logInfo); // 비가상 함수 호출
}

class BuyTransaction: public Transaction {
public:
	BuyTransaction( parameters ) :
		Transaction(createLogString(parameters)) { // 로그 정보를 기본 클래스 생성자로 넘김
			...
		}
private:
	static std::string createLogString( parameters );
};</pre></td></tr></table></li></ul></li></ul><p> </p><h1>10. 대입 연산자는 *this의 참조자를 반환하자</h1><h3>대입 연산자는 좌변 인자에 대한 참조자를 반환하도록 구현되어 있다</h3><ul><li><p>다음 코드는 우측 연관 연산으로 되어 있다</p><table class="wysiwyg-macro" data-macro-name="code" data-macro-id="9ac97a26-d4d5-464e-b423-3e9129ac6a92" data-macro-schema-version="1" style="background-image: url(/plugins/servlet/confluence/placeholder/macro-heading?definition=e2NvZGV9&amp;locale=en_GB&amp;version=2); background-repeat: no-repeat;" data-macro-body-type="PLAIN_TEXT"><tr><td class="wysiwyg-macro-body"><pre>x = (y = (z = 15)); // z 에 15가 대입되어 갱신


x = (y = z); // y 에 갱신된 z가 대입되어 갱신
 
x = y; // x 에 갱신된 y가 대입되어 갱신</pre></td></tr></table><p> </p><ul><li><p>위와 같이 대입 연산이 이뤄지는 이유는, = 대입 연산자가 우변을 인자로 받아서 좌변의 참조자를 반환하도록 구현되어 있기 때문이다. </p><table class="wysiwyg-macro" data-macro-name="code" data-macro-id="63621e50-dd5e-460c-9fbc-ff266434d3e2" data-macro-schema-version="1" style="background-image: url(/plugins/servlet/confluence/placeholder/macro-heading?definition=e2NvZGV9&amp;locale=en_GB&amp;version=2); background-repeat: no-repeat;" data-macro-body-type="PLAIN_TEXT"><tr><td class="wysiwyg-macro-body"><pre>class Widget {
public:
	...
	Widget&amp; operator=(const Widget&amp; rhs) { // return 타입이 현재 클래스의 참조자
	...
		return *this; // 좌변의 참조자
	}
	...
};</pre></td></tr></table></li><li>이 규약은 오랜 관례이며, 모든 기본 타입과 모든 표준 라이브러리가 지키고 있다.</li></ul></li></ul><h3>이 규약은 단순한 대입연산자 뿐만 아니라 모든 형태의 대입 연산자에서 지켜져야 한다</h3><ul><li><p>다른 형태의 대입 연산자 </p><table class="wysiwyg-macro" data-macro-name="code" data-macro-id="2dd47528-742b-4c03-8a36-d002e1beaaed" data-macro-schema-version="1" style="background-image: url(/plugins/servlet/confluence/placeholder/macro-heading?definition=e2NvZGV9&amp;locale=en_GB&amp;version=2); background-repeat: no-repeat;" data-macro-body-type="PLAIN_TEXT"><tr><td class="wysiwyg-macro-body"><pre>class Widget {
public:
	...

	Widget&amp; operator+=(const Widget&amp; rhs) { // +=, -=, *= ... 등에도 동일한 규약 적용
	...

		return *this; // 좌변의 참조자
	}

	Widget&amp; operator=(int rhs) { // 매개 변수 타입이 다르더라도 규약 적용
	...

		return *this; // 좌변의 참조자
	}
	...
};</pre></td></tr></table></li></ul><p> </p>
        <p>&nbsp;</p>

<p>&nbsp;</p>         <h1>11. operator=에서는 자기대입에 대한 처리가 빠지지 않도록 하자</h1><h3>operator=을 구현할 때, 어떤 객체가 그 자신에 대입되는 경우를 제대로 처리하도록 만듭시다.</h3><ul><li><p>원본 객체와 복사대상 객체의 주소를 비교해도 되고, 문장의 순서를 적절히 조정할 수도 있으며, 복사 후 맞바꾸기 기법을 써도 됩니다.</p></li><li>왜 그래야 하는가?<ul><li><p>자기 대입의 문제 </p><table class="wysiwyg-macro" data-macro-name="code" data-macro-id="201ae78b-098e-4121-87fe-0807cd3ee74c" data-macro-schema-version="1" style="background-image: url(/plugins/servlet/confluence/placeholder/macro-heading?definition=e2NvZGV9&amp;locale=en_GB&amp;version=2); background-repeat: no-repeat;" data-macro-body-type="PLAIN_TEXT"><tr><td class="wysiwyg-macro-body"><pre>class Widget { ... };
--
  | Widget w;
  | ...
  | w = w;</pre></td></tr></table><ul><li>문제가 있어 보이지만, 위 코드는 컴파일 실패하지 않는다</li><li>그 말은 <strong>누구나 실수할 수 있다</strong>는 의미</li></ul></li></ul></li><li><p>복사 후 맞바꾸기 기법?</p><table class="wysiwyg-macro" data-macro-name="code" data-macro-id="6bc56390-760f-4d44-be8f-da94357eaf84" data-macro-schema-version="1" style="background-image: url(/plugins/servlet/confluence/placeholder/macro-heading?definition=e2NvZGV9&amp;locale=en_GB&amp;version=2); background-repeat: no-repeat;" data-macro-body-type="PLAIN_TEXT"><tr><td class="wysiwyg-macro-body"><pre>class Widget {
  | ...
  | void swap(Widget &amp;rhs);    // *this의 데이터 및 rhs이 데이터를 맞바꾸기
  | ...
  | };
  |  
  | Widget&amp; Widget::operator=(const Widget&amp; rhs)
  | {
  | Widget temp(rhs);        // rhs의 데이터에 대해 사본을 생성
  | swap(temp);                // *this의 데이터를 그 사본의 것과 맞바꾸기
  | return *this;
  | }
  |  
  | Widget&amp; Widget::operator=(Widget rhs)    // rhs는 넘어온 원래 객체의 사본(값에 의한 전달)
  | {
  | swap(rhs);                            // *this의 데이터를 이 사본의 데이터와 맞바꾸기
  | return *this;
  | }
  |  
  | </pre></td></tr></table></li></ul><h3>두 개 이상의 객체에 대해 동작하는 함수가 있다면, 이 함수에 넘겨지는 객체들이 사실 같은 객체인 경우에 정확하게 동작하는지 확인해 보세요.</h3><h1>12. 객체의 모든 부분을 빠짐없이 복사하자</h1><h3>객체 복사 함수는 주어진 객체의 모든 데이터 멤버 및 모든 기본 클래스 부분을 빠뜨리지 말고 복사해야 합니다.</h3><ul><li><p>복사 생성자와 복사 대입 연산자는 비슷한 기능을 수행하게 될 텐데, 코드 중복을 피한다고 한쪽에서 다른 쪽을 호출하도록 하는 행위는 절대로 해선 안됨</p><ul><li><span style="color: rgb(32,31,32);">복사 생성자는 '초기화', 복사 대입 연산자는 '대입'의 기능을 수행하기 때문</span></li><li><span style="color: rgb(32,31,32);"><span style="color: rgb(32,31,32);">복사 생성자는 초기화리스트를 활용하기 때문에 한쪽에서 다른 쪽을 호출하는 건 안된다</span></span></li></ul></li><li><p><span style="color: rgb(32,31,32);"><span style="color: rgb(32,31,32);"><span style="color: rgb(32,31,32);">겹치는 부분이 많다면 그 대신, <strong>제 3의 함수로 빼서 호출 하는 방식</strong>으로 구현할 것 </span></span></span></p><table class="wysiwyg-macro" data-macro-name="code" data-macro-id="81e6e72e-4ac9-4e46-98c6-03008f992919" data-macro-schema-version="1" style="background-image: url(/plugins/servlet/confluence/placeholder/macro-heading?definition=e2NvZGV9&amp;locale=en_GB&amp;version=2); background-repeat: no-repeat;" data-macro-body-type="PLAIN_TEXT"><tr><td class="wysiwyg-macro-body"><pre>PriorityCustomer::PriorityCustomer(const PriorityCustomer&amp; rhs)
  | :priority(rhs.priority), Customer(rhs) // 부모 복사 생성자 호출 ( 초기화 리스트 )
  | {
  | logCall("PriorityCustomer copy construcor");
  | }
  |  
  | PriorityCustomer&amp; PriorityCustomer::operator=(const PriorityCustomer&amp; rhs)
  | {
  | logCall("PriorityCustomer copy assignment operator");
  | priority = rhs.priority;
  | Customer::operator=(rhs); // 부모 복사 대입 연산자 호출
  | return *this;
  | }</pre></td></tr></table><p><span style="color: rgb(32,31,32);"> </span></p><p> </p></li></ul><p> </p><h1>13. 자원 관리에는 객체가 그만</h1><h3>자원 누출을 막기 위해, 생성자 안에서 자원을 획득하고 소멸자에서 그것을 해제하는 RAII(Resource Acquisition Is Initialization)객체를 사용합시다.</h3><ul><li><p>RAII?</p><ul><li><p>디자인 패턴</p><ul><li><strong>리소스 획득은 초기화다</strong></li><li><p>획득한 자원은 가능한 빨리 해당 자원을 관리하는 객체에 넘겨줄 것</p></li></ul></li><li>스택에 할당된 메모리는 자동으로 해제된다는 것을 이용한 디자인 패턴</li></ul></li><li>tr1::shared_ptr(c++ 11부터는 std::shared_ptr), auto_ptr(c++11 부터는 deprecated, 대체제 : std::unique_ptr)가 RAII로 구현되어 있다.<ul><li>shared_ptr이 복사 시의 동작이 직관적이기 때문에 대게 낫다</li><li>auto_ptr은 복사되는 원본 객체를 null로 만든다</li><li>단, 이 두 포인터는 소멸자 내부에서 delete[]가 아니라 delete를 사용하므로, 동적으로 할당한 배열에 대해서 사용하지 말 것</li></ul></li></ul><p> </p><h1>14. 자원 관리 클래스의 복사 동작에 대해 진지하게 고찰하자</h1><h3>실제 자원을 직접 접근해야 하는 기존 API들도 많기 때문에, RAII클래스를 만들 때는 그 클래스가 관리하는 자원을 얻을 수 있는 방법을 열어 주어야 합니다.</h3><ul><li><p>auto_ptr과 shared_ptr은 힙에 생성되는 객체를 처리할 수 있는 스마트 포인터</p><ul><li>만약 힙에 생성되지 않는 자원은 어떻게 처리?<ul><li>예) 뮤텍스의 lock. 잠금 해제가 필요</li><li><p>이 때는 RAII를 적용한 클래스를 만들어야 할 것 </p><table class="wysiwyg-macro" data-macro-name="code" data-macro-id="1ba8751a-3bd2-41c1-a7d5-f743eb483fa8" data-macro-schema-version="1" style="background-image: url(/plugins/servlet/confluence/placeholder/macro-heading?definition=e2NvZGV9&amp;locale=en_GB&amp;version=2); background-repeat: no-repeat;" data-macro-body-type="PLAIN_TEXT"><tr><td class="wysiwyg-macro-body"><pre>class Lock{
  | public:
  | explicit Lock(Mutex* pm) : mutexPtr(pm)
  | {
  | lock(mutexPtr);
  | }
  | ~Lock()
  | {
  | unlock(mutexPtr);
  | }
  |  
  | private:
  | Mutex *mutexPtr;
  | }</pre></td></tr></table></li><li>위 RAII 객체가 복사할 때는 어떻게 처리?<ul><li>복사 금지</li><li><p>관리하는 자원에 대한 참조 카운팅 수행 </p><table class="wysiwyg-macro" data-macro-name="code" data-macro-id="87beeb7f-4603-40fc-9bc1-ce1db42363ad" data-macro-schema-version="1" style="background-image: url(/plugins/servlet/confluence/placeholder/macro-heading?definition=e2NvZGV9&amp;locale=en_GB&amp;version=2); background-repeat: no-repeat;" data-macro-body-type="PLAIN_TEXT"><tr><td class="wysiwyg-macro-body"><pre>class Lock{
  | public:
  | explicit Lock(Mutex *pm) : mutexPtr(pm, unlock)
  | {
  | lock(mutexPtr.get());
  | }
  |  
  | private:
  | std::shared_ptr&lt;Mutex> mutexPtr;
  | }</pre></td></tr></table></li><li>관리하고 있는 자원을 deep copy</li><li>관리하고 있는 자원의 소유권을 옮김<ul><li>auto_ptr 처럼<br /><ul><li>c++11 이후면 std:unique_ptr 활용</li></ul></li></ul></li></ul></li></ul></li></ul></li></ul><p> </p><h1>15. 자원 관리 클래스에서 관리되는 자원은 외부에서 접근할 수 있도록 하자</h1><h3>실제 자원을 직접 접근해야 하는 기존 API들도 많기 때문에, RAII클래스를 만들 때는 그 클래스가 관리하는 자원을 얻을 수 있는 방법을 열어 주어야 합니다</h3><ul style="list-style-type: square;"><li><p>RAII 객체에서 직접 실제 자원으로 변환할 방법이 필요</p><ul style="list-style-type: square;"><li>명시적 변환<ul style="list-style-type: square;"><li>get()과 같은 함수로 자원의 포인터를 얻을 수 있도록 한다</li></ul></li><li>암시적 변환<ul style="list-style-type: square;"><li>-&gt;와 *의 연산자 오버로딩으로 자원에 접근하도록 만들거나 암시적 변환 함수를 직접 제공</li></ul></li></ul></li></ul><p> </p><h3>자원 접근은 명시적 변환 혹은 암시적 변환을 통해 가능합니다. 안전성만 따지면 명시적 변환이 대체적으로 더 낫지만, 고객 편의성을 놓고 보면 암시적 변환이 괜찮습니다.</h3><h1>16. new 및 delete를 사용할 때는 형태를 반드시 맞추자</h1><h3>new 표현식에 []를 썼으면, 대응되는 delete 표현식에도 []를 써야 합니다. 마찬가지로 new 표현식에 []를 안 썼으면, 대응되는 delete 표현식에도 []를 쓰지 말아야 합니다</h3><ul><li><p>[ ]를 사용해 배열 요소로 할당했다면, 당연히 삭제도 배열 단위로 삭제해야 한다</p><ul><li>당연한 말 같지만, 누구나 실수할 수 있다</li></ul></li><li>실수의 여지를 줄이려면,<ul><li>배열 타입은 typedef로 만들지 않는 것이 좋다</li><li>string이나 vector 같은 좋은 클래스 템플릿이 있어서 잘 활용하면 동적 할당 배열이 필요해질 경우는 거의 없을 것<ul><li><strong>vector&lt;string&gt;</strong></li></ul></li></ul></li></ul><h1>17. new로 생성한 객체를 스마트 포인터에 저장하는 코드는 별도의 한 문장으로 만들자</h1><h3>new로 생성한 객체를 스마트 포인터로 넣는 코드는 별도의 한 문장으로 만듭시다. 이것이 안 되어 있으면, 예외가 발생될 때 디버깅하기 힘든 자원 누출이 초래될 수 있습니다.</h3><ul><li><p>다음 코드는 컴파일 된다 </p><table class="wysiwyg-macro" data-macro-name="code" data-macro-id="2bd90e00-2fc4-4ad9-b923-eabec6e4efa9" data-macro-schema-version="1" style="background-image: url(/plugins/servlet/confluence/placeholder/macro-heading?definition=e2NvZGV9&amp;locale=en_GB&amp;version=2); background-repeat: no-repeat;" data-macro-body-type="PLAIN_TEXT"><tr><td class="wysiwyg-macro-body"><pre>processWidget(shared_ptr&lt;Widget>(new Widget), getPriority());</pre></td></tr></table></li><li><p>그러나 다음 코드는 컴파일 실패 </p><table class="wysiwyg-macro" data-macro-name="code" data-macro-id="47e7e3b2-ad51-4374-a3f7-4065fca467db" data-macro-schema-version="1" style="background-image: url(/plugins/servlet/confluence/placeholder/macro-heading?definition=e2NvZGV9&amp;locale=en_GB&amp;version=2); background-repeat: no-repeat;" data-macro-body-type="PLAIN_TEXT"><tr><td class="wysiwyg-macro-body"><pre>void processWidget(std::shared_ptr&lt;Widget> pw, int priority);
  | // 호출
  | processWidget(new Widget, getPriority());</pre></td></tr></table><p> </p><ul><li>shared_ptr의 생성자는 explicit 키워드가 선언되어 있기 때문</li></ul></li><li>주의할 점<ul><li>컴파일러마다 함수 인자에 대한 연산 순서가 다르다</li><li>new Widget과 shared_ptr에 저장되는 사이에 getPriority()를 호출하던 도중 예외가 발생할 수 있음<ul><li>문제가 발생할 경우 디버깅도 굉장히 힘들다</li></ul></li></ul></li><li><p>따라서 다음 처럼 스마트 포인터에 객체를 저장하는 부분은 별도의 문장으로 만들 것 </p><table class="wysiwyg-macro" data-macro-name="code" data-macro-id="78e334dc-fe85-4d0d-93a8-d61a5a385358" data-macro-schema-version="1" style="background-image: url(/plugins/servlet/confluence/placeholder/macro-heading?definition=e2NvZGV9&amp;locale=en_GB&amp;version=2); background-repeat: no-repeat;" data-macro-body-type="PLAIN_TEXT"><tr><td class="wysiwyg-macro-body"><pre>std::shared_ptr&lt;Widget> pw(new Widget);
  | processWidget(pw, getPriority());</pre></td></tr></table></li><li><p>추가 예시 참고</p><table class="wysiwyg-macro" data-macro-name="code" data-macro-id="18f09813-01fa-46da-89e5-2ea611818648" data-macro-schema-version="1" style="background-image: url(/plugins/servlet/confluence/placeholder/macro-heading?definition=e2NvZGV9&amp;locale=en_GB&amp;version=2); background-repeat: no-repeat;" data-macro-body-type="PLAIN_TEXT"><tr><td class="wysiwyg-macro-body"><pre>// Function parameter pass by value involves copy initialization, not direct initialization.
  | class Example {
  | public:
  | Example() {}
  | explicit Example(const Example&amp; ex) {}
  | Example&amp; operator=(const Example&amp; ex) {}
  | };
  | void test(Example ex) {}
  | int main() {
  | Example ex;
  | test(Example());  // compile error! // means "Example test(Example)::ex = Example();"
  | test(ex);         // compile error! // means "Example test(Example)::ex = main()::ex;"
  | return 0;
  | }</pre></td></tr></table><p> </p><ul><li>함수 매개변수로 pass by value를 할 때는 direct-initialization이 아니라 copy-initialization으로 인식됨</li><li>따라서 위와 같이 compile error 발생</li></ul></li></ul><h1>18. 인터페이스 설계는 제대로 쓰기엔 쉽게, 엉터리로 쓰기엔 어렵게 하자</h1><h3>좋은 인터페이스는 제대로 쓰기엔 쉬우며 엉터리로 쓰기엔 어렵습니다. 인터페이스를 만들 때는 이 특성을 지닐 수 있도록 고민하고 또 고민합시다.</h3><ul><li><p>코드 예시 </p><table class="wysiwyg-macro" data-macro-name="code" data-macro-id="cdc2131a-bd39-42be-ad72-3a1319d03c6e" data-macro-schema-version="1" style="background-image: url(/plugins/servlet/confluence/placeholder/macro-heading?definition=e2NvZGV9&amp;locale=en_GB&amp;version=2); background-repeat: no-repeat;" data-macro-body-type="PLAIN_TEXT"><tr><td class="wysiwyg-macro-body"><pre>class BadDate {
  | public:
  | BadDate(int month, int day, int year);
  | };
  |  
  | class Month {
  | public:
  | static Month Jan;    // Incorrect!
  | static const Month&amp; Feb() {    // Case 1
  | static Month m(2);
  | return m;
  | }
  | static Month Mar() { return Month(3); }    // Case 2
  | private:
  | explicit Month(int m)
  | : month(m) {}
  | int month;
  | };
  |  
  | Month Month::Jan(1);
  | struct Day {
  | explicit Day(int d)
  | : day(d) {}
  | int day;
  | };
  | struct Year {
  | explicit Year(int y)
  | : year(y) {}
  | int year;
  | };
  | class Date {
  | public:
  | Date(Month month, Day day, Year year);
  | };
  | int main() {
  | BadDate badDate(1996, 2, 2);    // mistake of user!
  | Date date(Month::Feb(), Day(2), Year(1996));
  | }</pre></td></tr></table><p> </p><ul><li>BadDate에서 실수의 여지<ul><li><span style="color: rgb(32,31,32);">BadDate처럼 날짜를 int로만 받으면</span><ul><li><span style="color: rgb(32,31,32);">사용자의 실수로 인해 parameter의 순서가 바뀌는 일이 생길 수 있음</span></li><li><span style="color: rgb(32,31,32);">따라서 사용자가 명시적으로 타입을 지정하도록 강제한다면</span><ul><li><strong><span style="color: rgb(32,31,32);">컴파일 타임에 실수를 알 수 있다</span></strong></li></ul></li></ul></li></ul></li><li>Month 클래스 <br /><ul><li>BadDate에서 개선하여, 각각 Month, Day, Year에 해당하는 클래스(혹은 구조체)를 만들고, 생성자를 explicit으로 만들었다<ul><li>사용자가 Year(1996)과 같이 타입과 값을 함께 명시하도록 함으로서 실수를 방지</li></ul></li><li>더 나아가 사용자에게 유효값만을 강제하고 싶을 경우,<ul><li>유효한 Month의 집합을 미리 정의<ul><li>단, static으로 객체들의 집합을 미리 정의해 놓으면 안됨<ul><li>비지역 정적 객체의 초기화 순서를 예측할 수 없기 때문</li></ul></li></ul></li></ul></li><li>Case 1의 경우<ul><li>집합 객체를 읽기만 했을 경우 새로운 객체 생성를 막기 위해서 사용</li><li>이 때 비지역 정적 객체의 초기화 여부를 check하기 위한 코드가 함수 처음에 들어가므로 이에 따른 overload가 있다는 점은 염두에 둘 것</li><li>또한 멀티쓰레드 환경에서 동기화문제가 발생하지 않을 경우에만 사용가능</li></ul></li><li>Case 2가 좀 더 범용적</li></ul></li></ul></li></ul><h3>주의할 점</h3><ul style="list-style-type: square;"><li>교차 DLL 문제 (cross-DLL problem)<ul style="list-style-type: square;"><li>참고 링크 : <a href="https://stackoverflow.com/questions/443147/c-mix-new-delete-between-libs">https://stackoverflow.com/questions/443147/c-mix-new-delete-between-libs</a></li></ul></li></ul><p> </p><h1>19. 클래스 설계는 타입 설계와 똑같이 취급하자</h1><h3>클래스 설계는 타입 설계입니다. 새로운 타입을 정의하기 전에, 이번 항목에 나온 모든 고려사항을 빠짐없이 점검해 보십시오.</h3><ul><li><p>새로 정의한 타입의 객체 생성 및 소멸은 어떻게 이루어져야 하는가?</p><ul><li>이 부분에 따라 클래스의 생성자 및 소멸자의 설계가 변겸됨</li><li><span>메모리 할당 함수(new, delete) 를 직접 작성할 경우에는 이들 함수의 설계에도 영향을 줌</span></li></ul></li><li><p>객체 초기화는 객체 대입과 어떻게 달라야 하는가?</p><ul><li><span> 생성자와 대입 연산자의 동작 및 둘 사이의 차이점을 결정짓는 요소</span></li></ul></li><li><p>새로운 타입으로 만든 객체가 값에 의해 전달되는 경우에 어떤 의미를 줄 것인가?</p><ul><li>어떤 타입에 대해서 값에 의한 전달을 구현하는 쪽은 복사 생성자인데, 해당 부분에 대한 설계를 어떻게 했느냐는 의미</li></ul></li><li><p>새로운 타입이 가질 수 있는 적법한 값에 대한 제약은 무엇으로 잡을 것인가?</p><ul><li><p>특정 클래스의 데이터 멤버는 몇 가지 값 조합에만 유효하거나, 반대로 특정 값에 대해서는 유효하지 않을 수 있다</p></li><li><p>이러한 특징은 클래스의 불변속성(invariant)이라고 함</p><ul><li><p>클래스 차원에서 일관성 있게 지켜주어야 한다</p></li></ul></li><li><p>예시 </p><table class="wysiwyg-macro" data-macro-name="code" data-macro-id="15a4c518-3c52-4324-b7ed-13ce930ef6a0" data-macro-schema-version="1" style="background-image: url(/plugins/servlet/confluence/placeholder/macro-heading?definition=e2NvZGV9&amp;locale=en_GB&amp;version=2); background-repeat: no-repeat;" data-macro-body-type="PLAIN_TEXT"><tr><td class="wysiwyg-macro-body"><pre>class Rational
  | {
  | public:
  | Rational(int n = 0, int d = 1);
  | ~Rational();
  |  
  | public:
  | void setDenominator(int d)
  | {
  | d == 0 ? error_msg("zero divide") : denominator = d;
  | }
  |  
  |  
  | private:
  | int numerator, denominator;
  | };</pre></td></tr></table><ul><li>denominator가 0이 되지 못하도록 막았다</li></ul></li></ul></li><li><p>기존의 클래스 상속 계통망(inheritance graph)에 맞출 것인가?</p><ul><li><p>이미 있는 클래스로부터 상속시킨다고 하면, 당연히 해당 부모 클래스에 의해 제약을 받게 됨</p><ul><li><p>특히 멤버 함수의 가상, 비가상 여부는 가장 큰 요인</p></li></ul></li><li><p>반대로 해당 클래스를 부모 클래스로써 다른 클래스에 상속 시킬 목적으로 설계한다면, 어떤 함수를 가상화 할지도 중요한 결정 요인</p></li></ul></li><li><p>어떤 종류의 타입 변환을 허용할 것인가?</p><ul><li><p>암시적(implicitly) 변환을 허용?</p><ul><li><p>operator T2 와 같은 함수를 따로 준비하던가, 비명시 호출 생성자를 T2의 멤버로 만들어야 함</p></li></ul></li><li><p>명시적(explicit) 타입 변환만 허용?</p><ul><li><p>해당 변환을 맡는 별도 이름의 함수를 만들되 타입 변환 연산자 ( 인자 하나로 호출되는 ) 혹은 비명시호출 생성자는 만들지 말아야 함</p></li></ul></li></ul></li><li><p>어떤 연산자와 함수를 두어야 의미가 있을까?</p><ul><li>클래스 멤버 함수의 목적이 여기서 결정</li></ul></li><li><p>표준 함수들 중 어떤 것을 허용하지 말 것인가?</p></li><li><p>새로운 타입의 멤버에 대한 접근권한을 어느 쪽에 줄 것인가?</p><ul><li>어떤 클래스 멤버를 public, protected, private 영역에 둘 것인가를 결정</li><li>또한 프렌드 함수 및 클래스, 중첩 클래스에 대한 결정에도 영향</li></ul></li><li><p>'선언되지 않은 인터페이스'로 무엇을 둘 것인가?</p><ul><li><p>새로 만들 타입이 제공할 보장이 어떤 종류인지</p></li><li><p>보장하겠다고 선택할 수 있는 후보</p><ul><li><p>수행 성능 및 예외 안전성, 자원 사용</p></li></ul></li><li>보장을 결정하면 그에 맞는 제약도 같이 결정된다</li></ul></li><li><p>새로 만드는 타입이 얼마나 일반적인가?</p><ul><li><span>단순히 다른 클래스 하나가 아니라 동일 계열의 타입군 전체를 정의해야 하는 상황이라면,<br /></span>=&gt; 새로운 클래스가 아닌 새로운 클래스 템플릿을 정의해야 한다.</li></ul></li><li><p>정말로 꼭 필요한 타입인가?</p><ul><li>단순히 비멤버 함수를 새롭게 정의하거나, 템플릿을 몇 개 더 정의해서 해결된다면<br />=&gt; 굳이 새 클래스를 정의할 필요는 없다</li></ul></li></ul><h1>20. '값에 의한 전달'보다는 '상수객체 참조자에 의한 전달' 방식을 택하는 편이 대개 낫다</h1><h3>'값에 의한 전달'보다는 '상수 객체 참조자에 의한 전달'을 선호합시다. 대체적으로 효율적일 뿐만 아니라 복사손실 문제까지 막아 줍니다.</h3><ul><li><p>c++은 기본적으로 c에서부터 pass-by-value 방식 사용</p><ul><li><p>이로 인해 매개변수는 인자의 사본을 통해 초기화되며, 함수를 호출한 쪽은 그 함수가 반환한 값의 사본을 돌려받음</p></li><li><p>그리고 이 사본을 만들어내는 곳이 복사 생성자</p><ul><li><p>여기서 고비용이 발생할 수 있음</p></li></ul></li></ul></li><li><p>따라서 다음처럼 상수 객체에 대한 참조자 전달 방식을 추천 </p><table class="wysiwyg-macro" data-macro-name="code" data-macro-id="0c25f338-f036-4fff-a8aa-2816202af562" data-macro-schema-version="1" style="background-image: url(/plugins/servlet/confluence/placeholder/macro-heading?definition=e2NvZGV9&amp;locale=en_GB&amp;version=2); background-repeat: no-repeat;" data-macro-body-type="PLAIN_TEXT"><tr><td class="wysiwyg-macro-body"><pre>bool validateStudent(const Student&amp; s);</pre></td></tr></table><p> </p><ul><li>복사 손실 문제 사라짐</li><li>인자는 const이므로 변화로부터 안전</li></ul></li></ul><h3>단, 기본제공 타입 및 STL 반복자, 그리고 함수 객체 타입은 '값에 의한 전달'이 더 적절</h3>
  | <p>&nbsp;</p>
<html>
<body>
<!--StartFragment-->

<p>&nbsp;</p>         <h1>11. operator=에서는 자기대입에 대한 처리가 빠지지 않도록 하자</h1><h3>operator=을 구현할 때, 어떤 객체가 그 자신에 대입되는 경우를 제대로 처리하도록 만듭시다.</h3><ul><li><p>원본 객체와 복사대상 객체의 주소를 비교해도 되고, 문장의 순서를 적절히 조정할 수도 있으며, 복사 후 맞바꾸기 기법을 써도 됩니다.</p></li><li>왜 그래야 하는가?<ul><li><p>자기 대입의 문제 </p><table class="wysiwyg-macro" data-macro-name="code" data-macro-id="201ae78b-098e-4121-87fe-0807cd3ee74c" data-macro-schema-version="1" style="background-image: url(/plugins/servlet/confluence/placeholder/macro-heading?definition=e2NvZGV9&amp;locale=en_GB&amp;version=2); background-repeat: no-repeat;" data-macro-body-type="PLAIN_TEXT"><tr><td class="wysiwyg-macro-body"><pre>class Widget { ... };
--
  | Widget w;
  | ...
  | w = w;</pre></td></tr></table><ul><li>문제가 있어 보이지만, 위 코드는 컴파일 실패하지 않는다</li><li>그 말은 <strong>누구나 실수할 수 있다</strong>는 의미</li></ul></li></ul></li><li><p>복사 후 맞바꾸기 기법?</p><table class="wysiwyg-macro" data-macro-name="code" data-macro-id="6bc56390-760f-4d44-be8f-da94357eaf84" data-macro-schema-version="1" style="background-image: url(/plugins/servlet/confluence/placeholder/macro-heading?definition=e2NvZGV9&amp;locale=en_GB&amp;version=2); background-repeat: no-repeat;" data-macro-body-type="PLAIN_TEXT"><tr><td class="wysiwyg-macro-body"><pre>class Widget {
  | ...
  | void swap(Widget &amp;rhs);    // *this의 데이터 및 rhs이 데이터를 맞바꾸기
  | ...
  | };
  |  
  | Widget&amp; Widget::operator=(const Widget&amp; rhs)
  | {
  | Widget temp(rhs);        // rhs의 데이터에 대해 사본을 생성
  | swap(temp);                // *this의 데이터를 그 사본의 것과 맞바꾸기
  | return *this;
  | }
  |  
  | Widget&amp; Widget::operator=(Widget rhs)    // rhs는 넘어온 원래 객체의 사본(값에 의한 전달)
  | {
  | swap(rhs);                            // *this의 데이터를 이 사본의 데이터와 맞바꾸기
  | return *this;
  | }
  |  
  | </pre></td></tr></table></li></ul><h3>두 개 이상의 객체에 대해 동작하는 함수가 있다면, 이 함수에 넘겨지는 객체들이 사실 같은 객체인 경우에 정확하게 동작하는지 확인해 보세요.</h3><h1>12. 객체의 모든 부분을 빠짐없이 복사하자</h1><h3>객체 복사 함수는 주어진 객체의 모든 데이터 멤버 및 모든 기본 클래스 부분을 빠뜨리지 말고 복사해야 합니다.</h3><ul><li><p>복사 생성자와 복사 대입 연산자는 비슷한 기능을 수행하게 될 텐데, 코드 중복을 피한다고 한쪽에서 다른 쪽을 호출하도록 하는 행위는 절대로 해선 안됨</p><ul><li><span style="color: rgb(32,31,32);">복사 생성자는 '초기화', 복사 대입 연산자는 '대입'의 기능을 수행하기 때문</span></li><li><span style="color: rgb(32,31,32);"><span style="color: rgb(32,31,32);">복사 생성자는 초기화리스트를 활용하기 때문에 한쪽에서 다른 쪽을 호출하는 건 안된다</span></span></li></ul></li><li><p><span style="color: rgb(32,31,32);"><span style="color: rgb(32,31,32);"><span style="color: rgb(32,31,32);">겹치는 부분이 많다면 그 대신, <strong>제 3의 함수로 빼서 호출 하는 방식</strong>으로 구현할 것 </span></span></span></p><table class="wysiwyg-macro" data-macro-name="code" data-macro-id="81e6e72e-4ac9-4e46-98c6-03008f992919" data-macro-schema-version="1" style="background-image: url(/plugins/servlet/confluence/placeholder/macro-heading?definition=e2NvZGV9&amp;locale=en_GB&amp;version=2); background-repeat: no-repeat;" data-macro-body-type="PLAIN_TEXT"><tr><td class="wysiwyg-macro-body"><pre>PriorityCustomer::PriorityCustomer(const PriorityCustomer&amp; rhs)
  | :priority(rhs.priority), Customer(rhs) // 부모 복사 생성자 호출 ( 초기화 리스트 )
  | {
  | logCall("PriorityCustomer copy construcor");
  | }
  |  
  | PriorityCustomer&amp; PriorityCustomer::operator=(const PriorityCustomer&amp; rhs)
  | {
  | logCall("PriorityCustomer copy assignment operator");
  | priority = rhs.priority;
  | Customer::operator=(rhs); // 부모 복사 대입 연산자 호출
  | return *this;
  | }</pre></td></tr></table><p><span style="color: rgb(32,31,32);"> </span></p><p> </p></li></ul><p> </p><h1>13. 자원 관리에는 객체가 그만</h1><h3>자원 누출을 막기 위해, 생성자 안에서 자원을 획득하고 소멸자에서 그것을 해제하는 RAII(Resource Acquisition Is Initialization)객체를 사용합시다.</h3><ul><li><p>RAII?</p><ul><li><p>디자인 패턴</p><ul><li><strong>리소스 획득은 초기화다</strong></li><li><p>획득한 자원은 가능한 빨리 해당 자원을 관리하는 객체에 넘겨줄 것</p></li></ul></li><li>스택에 할당된 메모리는 자동으로 해제된다는 것을 이용한 디자인 패턴</li></ul></li><li>tr1::shared_ptr(c++ 11부터는 std::shared_ptr), auto_ptr(c++11 부터는 deprecated, 대체제 : std::unique_ptr)가 RAII로 구현되어 있다.<ul><li>shared_ptr이 복사 시의 동작이 직관적이기 때문에 대게 낫다</li><li>auto_ptr은 복사되는 원본 객체를 null로 만든다</li><li>단, 이 두 포인터는 소멸자 내부에서 delete[]가 아니라 delete를 사용하므로, 동적으로 할당한 배열에 대해서 사용하지 말 것</li></ul></li></ul><p> </p><h1>14. 자원 관리 클래스의 복사 동작에 대해 진지하게 고찰하자</h1><h3>실제 자원을 직접 접근해야 하는 기존 API들도 많기 때문에, RAII클래스를 만들 때는 그 클래스가 관리하는 자원을 얻을 수 있는 방법을 열어 주어야 합니다.</h3><ul><li><p>auto_ptr과 shared_ptr은 힙에 생성되는 객체를 처리할 수 있는 스마트 포인터</p><ul><li>만약 힙에 생성되지 않는 자원은 어떻게 처리?<ul><li>예) 뮤텍스의 lock. 잠금 해제가 필요</li><li><p>이 때는 RAII를 적용한 클래스를 만들어야 할 것 </p><table class="wysiwyg-macro" data-macro-name="code" data-macro-id="1ba8751a-3bd2-41c1-a7d5-f743eb483fa8" data-macro-schema-version="1" style="background-image: url(/plugins/servlet/confluence/placeholder/macro-heading?definition=e2NvZGV9&amp;locale=en_GB&amp;version=2); background-repeat: no-repeat;" data-macro-body-type="PLAIN_TEXT"><tr><td class="wysiwyg-macro-body"><pre>class Lock{
  | public:
  | explicit Lock(Mutex* pm) : mutexPtr(pm)
  | {
  | lock(mutexPtr);
  | }
  | ~Lock()
  | {
  | unlock(mutexPtr);
  | }
  |  
  | private:
  | Mutex *mutexPtr;
  | }</pre></td></tr></table></li><li>위 RAII 객체가 복사할 때는 어떻게 처리?<ul><li>복사 금지</li><li><p>관리하는 자원에 대한 참조 카운팅 수행 </p><table class="wysiwyg-macro" data-macro-name="code" data-macro-id="87beeb7f-4603-40fc-9bc1-ce1db42363ad" data-macro-schema-version="1" style="background-image: url(/plugins/servlet/confluence/placeholder/macro-heading?definition=e2NvZGV9&amp;locale=en_GB&amp;version=2); background-repeat: no-repeat;" data-macro-body-type="PLAIN_TEXT"><tr><td class="wysiwyg-macro-body"><pre>class Lock{
  | public:
  | explicit Lock(Mutex *pm) : mutexPtr(pm, unlock)
  | {
  | lock(mutexPtr.get());
  | }
  |  
  | private:
  | std::shared_ptr&lt;Mutex> mutexPtr;
  | }</pre></td></tr></table></li><li>관리하고 있는 자원을 deep copy</li><li>관리하고 있는 자원의 소유권을 옮김<ul><li>auto_ptr 처럼<br /><ul><li>c++11 이후면 std:unique_ptr 활용</li></ul></li></ul></li></ul></li></ul></li></ul></li></ul><p> </p><h1>15. 자원 관리 클래스에서 관리되는 자원은 외부에서 접근할 수 있도록 하자</h1><h3>실제 자원을 직접 접근해야 하는 기존 API들도 많기 때문에, RAII클래스를 만들 때는 그 클래스가 관리하는 자원을 얻을 수 있는 방법을 열어 주어야 합니다</h3><ul style="list-style-type: square;"><li><p>RAII 객체에서 직접 실제 자원으로 변환할 방법이 필요</p><ul style="list-style-type: square;"><li>명시적 변환<ul style="list-style-type: square;"><li>get()과 같은 함수로 자원의 포인터를 얻을 수 있도록 한다</li></ul></li><li>암시적 변환<ul style="list-style-type: square;"><li>-&gt;와 *의 연산자 오버로딩으로 자원에 접근하도록 만들거나 암시적 변환 함수를 직접 제공</li></ul></li></ul></li></ul><p> </p><h3>자원 접근은 명시적 변환 혹은 암시적 변환을 통해 가능합니다. 안전성만 따지면 명시적 변환이 대체적으로 더 낫지만, 고객 편의성을 놓고 보면 암시적 변환이 괜찮습니다.</h3><h1>16. new 및 delete를 사용할 때는 형태를 반드시 맞추자</h1><h3>new 표현식에 []를 썼으면, 대응되는 delete 표현식에도 []를 써야 합니다. 마찬가지로 new 표현식에 []를 안 썼으면, 대응되는 delete 표현식에도 []를 쓰지 말아야 합니다</h3><ul><li><p>[ ]를 사용해 배열 요소로 할당했다면, 당연히 삭제도 배열 단위로 삭제해야 한다</p><ul><li>당연한 말 같지만, 누구나 실수할 수 있다</li></ul></li><li>실수의 여지를 줄이려면,<ul><li>배열 타입은 typedef로 만들지 않는 것이 좋다</li><li>string이나 vector 같은 좋은 클래스 템플릿이 있어서 잘 활용하면 동적 할당 배열이 필요해질 경우는 거의 없을 것<ul><li><strong>vector&lt;string&gt;</strong></li></ul></li></ul></li></ul><h1>17. new로 생성한 객체를 스마트 포인터에 저장하는 코드는 별도의 한 문장으로 만들자</h1><h3>new로 생성한 객체를 스마트 포인터로 넣는 코드는 별도의 한 문장으로 만듭시다. 이것이 안 되어 있으면, 예외가 발생될 때 디버깅하기 힘든 자원 누출이 초래될 수 있습니다.</h3><ul><li><p>다음 코드는 컴파일 된다 </p><table class="wysiwyg-macro" data-macro-name="code" data-macro-id="2bd90e00-2fc4-4ad9-b923-eabec6e4efa9" data-macro-schema-version="1" style="background-image: url(/plugins/servlet/confluence/placeholder/macro-heading?definition=e2NvZGV9&amp;locale=en_GB&amp;version=2); background-repeat: no-repeat;" data-macro-body-type="PLAIN_TEXT"><tr><td class="wysiwyg-macro-body"><pre>processWidget(shared_ptr&lt;Widget>(new Widget), getPriority());</pre></td></tr></table></li><li><p>그러나 다음 코드는 컴파일 실패 </p><table class="wysiwyg-macro" data-macro-name="code" data-macro-id="47e7e3b2-ad51-4374-a3f7-4065fca467db" data-macro-schema-version="1" style="background-image: url(/plugins/servlet/confluence/placeholder/macro-heading?definition=e2NvZGV9&amp;locale=en_GB&amp;version=2); background-repeat: no-repeat;" data-macro-body-type="PLAIN_TEXT"><tr><td class="wysiwyg-macro-body"><pre>void processWidget(std::shared_ptr&lt;Widget> pw, int priority);
  | // 호출
  | processWidget(new Widget, getPriority());</pre></td></tr></table><p> </p><ul><li>shared_ptr의 생성자는 explicit 키워드가 선언되어 있기 때문</li></ul></li><li>주의할 점<ul><li>컴파일러마다 함수 인자에 대한 연산 순서가 다르다</li><li>new Widget과 shared_ptr에 저장되는 사이에 getPriority()를 호출하던 도중 예외가 발생할 수 있음<ul><li>문제가 발생할 경우 디버깅도 굉장히 힘들다</li></ul></li></ul></li><li><p>따라서 다음 처럼 스마트 포인터에 객체를 저장하는 부분은 별도의 문장으로 만들 것 </p><table class="wysiwyg-macro" data-macro-name="code" data-macro-id="78e334dc-fe85-4d0d-93a8-d61a5a385358" data-macro-schema-version="1" style="background-image: url(/plugins/servlet/confluence/placeholder/macro-heading?definition=e2NvZGV9&amp;locale=en_GB&amp;version=2); background-repeat: no-repeat;" data-macro-body-type="PLAIN_TEXT"><tr><td class="wysiwyg-macro-body"><pre>std::shared_ptr&lt;Widget> pw(new Widget);
  | processWidget(pw, getPriority());</pre></td></tr></table></li><li><p>추가 예시 참고</p><table class="wysiwyg-macro" data-macro-name="code" data-macro-id="18f09813-01fa-46da-89e5-2ea611818648" data-macro-schema-version="1" style="background-image: url(/plugins/servlet/confluence/placeholder/macro-heading?definition=e2NvZGV9&amp;locale=en_GB&amp;version=2); background-repeat: no-repeat;" data-macro-body-type="PLAIN_TEXT"><tr><td class="wysiwyg-macro-body"><pre>// Function parameter pass by value involves copy initialization, not direct initialization.
  | class Example {
  | public:
  | Example() {}
  | explicit Example(const Example&amp; ex) {}
  | Example&amp; operator=(const Example&amp; ex) {}
  | };
  | void test(Example ex) {}
  | int main() {
  | Example ex;
  | test(Example());  // compile error! // means "Example test(Example)::ex = Example();"
  | test(ex);         // compile error! // means "Example test(Example)::ex = main()::ex;"
  | return 0;
  | }</pre></td></tr></table><p> </p><ul><li>함수 매개변수로 pass by value를 할 때는 direct-initialization이 아니라 copy-initialization으로 인식됨</li><li>따라서 위와 같이 compile error 발생</li></ul></li></ul><h1>18. 인터페이스 설계는 제대로 쓰기엔 쉽게, 엉터리로 쓰기엔 어렵게 하자</h1><h3>좋은 인터페이스는 제대로 쓰기엔 쉬우며 엉터리로 쓰기엔 어렵습니다. 인터페이스를 만들 때는 이 특성을 지닐 수 있도록 고민하고 또 고민합시다.</h3><ul><li><p>코드 예시 </p><table class="wysiwyg-macro" data-macro-name="code" data-macro-id="cdc2131a-bd39-42be-ad72-3a1319d03c6e" data-macro-schema-version="1" style="background-image: url(/plugins/servlet/confluence/placeholder/macro-heading?definition=e2NvZGV9&amp;locale=en_GB&amp;version=2); background-repeat: no-repeat;" data-macro-body-type="PLAIN_TEXT"><tr><td class="wysiwyg-macro-body"><pre>class BadDate {
  | public:
  | BadDate(int month, int day, int year);
  | };
  |  
  | class Month {
  | public:
  | static Month Jan;    // Incorrect!
  | static const Month&amp; Feb() {    // Case 1
  | static Month m(2);
  | return m;
  | }
  | static Month Mar() { return Month(3); }    // Case 2
  | private:
  | explicit Month(int m)
  | : month(m) {}
  | int month;
  | };
  |  
  | Month Month::Jan(1);
  | struct Day {
  | explicit Day(int d)
  | : day(d) {}
  | int day;
  | };
  | struct Year {
  | explicit Year(int y)
  | : year(y) {}
  | int year;
  | };
  | class Date {
  | public:
  | Date(Month month, Day day, Year year);
  | };
  | int main() {
  | BadDate badDate(1996, 2, 2);    // mistake of user!
  | Date date(Month::Feb(), Day(2), Year(1996));
  | }</pre></td></tr></table><p> </p><ul><li>BadDate에서 실수의 여지<ul><li><span style="color: rgb(32,31,32);">BadDate처럼 날짜를 int로만 받으면</span><ul><li><span style="color: rgb(32,31,32);">사용자의 실수로 인해 parameter의 순서가 바뀌는 일이 생길 수 있음</span></li><li><span style="color: rgb(32,31,32);">따라서 사용자가 명시적으로 타입을 지정하도록 강제한다면</span><ul><li><strong><span style="color: rgb(32,31,32);">컴파일 타임에 실수를 알 수 있다</span></strong></li></ul></li></ul></li></ul></li><li>Month 클래스 <br /><ul><li>BadDate에서 개선하여, 각각 Month, Day, Year에 해당하는 클래스(혹은 구조체)를 만들고, 생성자를 explicit으로 만들었다<ul><li>사용자가 Year(1996)과 같이 타입과 값을 함께 명시하도록 함으로서 실수를 방지</li></ul></li><li>더 나아가 사용자에게 유효값만을 강제하고 싶을 경우,<ul><li>유효한 Month의 집합을 미리 정의<ul><li>단, static으로 객체들의 집합을 미리 정의해 놓으면 안됨<ul><li>비지역 정적 객체의 초기화 순서를 예측할 수 없기 때문</li></ul></li></ul></li></ul></li><li>Case 1의 경우<ul><li>집합 객체를 읽기만 했을 경우 새로운 객체 생성를 막기 위해서 사용</li><li>이 때 비지역 정적 객체의 초기화 여부를 check하기 위한 코드가 함수 처음에 들어가므로 이에 따른 overload가 있다는 점은 염두에 둘 것</li><li>또한 멀티쓰레드 환경에서 동기화문제가 발생하지 않을 경우에만 사용가능</li></ul></li><li>Case 2가 좀 더 범용적</li></ul></li></ul></li></ul><h3>주의할 점</h3><ul style="list-style-type: square;"><li>교차 DLL 문제 (cross-DLL problem)<ul style="list-style-type: square;"><li>참고 링크 : <a href="https://stackoverflow.com/questions/443147/c-mix-new-delete-between-libs">https://stackoverflow.com/questions/443147/c-mix-new-delete-between-libs</a></li></ul></li></ul><p> </p><h1>19. 클래스 설계는 타입 설계와 똑같이 취급하자</h1><h3>클래스 설계는 타입 설계입니다. 새로운 타입을 정의하기 전에, 이번 항목에 나온 모든 고려사항을 빠짐없이 점검해 보십시오.</h3><ul><li><p>새로 정의한 타입의 객체 생성 및 소멸은 어떻게 이루어져야 하는가?</p><ul><li>이 부분에 따라 클래스의 생성자 및 소멸자의 설계가 변겸됨</li><li><span>메모리 할당 함수(new, delete) 를 직접 작성할 경우에는 이들 함수의 설계에도 영향을 줌</span></li></ul></li><li><p>객체 초기화는 객체 대입과 어떻게 달라야 하는가?</p><ul><li><span> 생성자와 대입 연산자의 동작 및 둘 사이의 차이점을 결정짓는 요소</span></li></ul></li><li><p>새로운 타입으로 만든 객체가 값에 의해 전달되는 경우에 어떤 의미를 줄 것인가?</p><ul><li>어떤 타입에 대해서 값에 의한 전달을 구현하는 쪽은 복사 생성자인데, 해당 부분에 대한 설계를 어떻게 했느냐는 의미</li></ul></li><li><p>새로운 타입이 가질 수 있는 적법한 값에 대한 제약은 무엇으로 잡을 것인가?</p><ul><li><p>특정 클래스의 데이터 멤버는 몇 가지 값 조합에만 유효하거나, 반대로 특정 값에 대해서는 유효하지 않을 수 있다</p></li><li><p>이러한 특징은 클래스의 불변속성(invariant)이라고 함</p><ul><li><p>클래스 차원에서 일관성 있게 지켜주어야 한다</p></li></ul></li><li><p>예시 </p><table class="wysiwyg-macro" data-macro-name="code" data-macro-id="15a4c518-3c52-4324-b7ed-13ce930ef6a0" data-macro-schema-version="1" style="background-image: url(/plugins/servlet/confluence/placeholder/macro-heading?definition=e2NvZGV9&amp;locale=en_GB&amp;version=2); background-repeat: no-repeat;" data-macro-body-type="PLAIN_TEXT"><tr><td class="wysiwyg-macro-body"><pre>class Rational
  | {
  | public:
  | Rational(int n = 0, int d = 1);
  | ~Rational();
  |  
  | public:
  | void setDenominator(int d)
  | {
  | d == 0 ? error_msg("zero divide") : denominator = d;
  | }
  |  
  |  
  | private:
  | int numerator, denominator;
  | };</pre></td></tr></table><ul><li>denominator가 0이 되지 못하도록 막았다</li></ul></li></ul></li><li><p>기존의 클래스 상속 계통망(inheritance graph)에 맞출 것인가?</p><ul><li><p>이미 있는 클래스로부터 상속시킨다고 하면, 당연히 해당 부모 클래스에 의해 제약을 받게 됨</p><ul><li><p>특히 멤버 함수의 가상, 비가상 여부는 가장 큰 요인</p></li></ul></li><li><p>반대로 해당 클래스를 부모 클래스로써 다른 클래스에 상속 시킬 목적으로 설계한다면, 어떤 함수를 가상화 할지도 중요한 결정 요인</p></li></ul></li><li><p>어떤 종류의 타입 변환을 허용할 것인가?</p><ul><li><p>암시적(implicitly) 변환을 허용?</p><ul><li><p>operator T2 와 같은 함수를 따로 준비하던가, 비명시 호출 생성자를 T2의 멤버로 만들어야 함</p></li></ul></li><li><p>명시적(explicit) 타입 변환만 허용?</p><ul><li><p>해당 변환을 맡는 별도 이름의 함수를 만들되 타입 변환 연산자 ( 인자 하나로 호출되는 ) 혹은 비명시호출 생성자는 만들지 말아야 함</p></li></ul></li></ul></li><li><p>어떤 연산자와 함수를 두어야 의미가 있을까?</p><ul><li>클래스 멤버 함수의 목적이 여기서 결정</li></ul></li><li><p>표준 함수들 중 어떤 것을 허용하지 말 것인가?</p></li><li><p>새로운 타입의 멤버에 대한 접근권한을 어느 쪽에 줄 것인가?</p><ul><li>어떤 클래스 멤버를 public, protected, private 영역에 둘 것인가를 결정</li><li>또한 프렌드 함수 및 클래스, 중첩 클래스에 대한 결정에도 영향</li></ul></li><li><p>'선언되지 않은 인터페이스'로 무엇을 둘 것인가?</p><ul><li><p>새로 만들 타입이 제공할 보장이 어떤 종류인지</p></li><li><p>보장하겠다고 선택할 수 있는 후보</p><ul><li><p>수행 성능 및 예외 안전성, 자원 사용</p></li></ul></li><li>보장을 결정하면 그에 맞는 제약도 같이 결정된다</li></ul></li><li><p>새로 만드는 타입이 얼마나 일반적인가?</p><ul><li><span>단순히 다른 클래스 하나가 아니라 동일 계열의 타입군 전체를 정의해야 하는 상황이라면,<br /></span>=&gt; 새로운 클래스가 아닌 새로운 클래스 템플릿을 정의해야 한다.</li></ul></li><li><p>정말로 꼭 필요한 타입인가?</p><ul><li>단순히 비멤버 함수를 새롭게 정의하거나, 템플릿을 몇 개 더 정의해서 해결된다면<br />=&gt; 굳이 새 클래스를 정의할 필요는 없다</li></ul></li></ul><h1>20. '값에 의한 전달'보다는 '상수객체 참조자에 의한 전달' 방식을 택하는 편이 대개 낫다</h1><h3>'값에 의한 전달'보다는 '상수 객체 참조자에 의한 전달'을 선호합시다. 대체적으로 효율적일 뿐만 아니라 복사손실 문제까지 막아 줍니다.</h3><ul><li><p>c++은 기본적으로 c에서부터 pass-by-value 방식 사용</p><ul><li><p>이로 인해 매개변수는 인자의 사본을 통해 초기화되며, 함수를 호출한 쪽은 그 함수가 반환한 값의 사본을 돌려받음</p></li><li><p>그리고 이 사본을 만들어내는 곳이 복사 생성자</p><ul><li><p>여기서 고비용이 발생할 수 있음</p></li></ul></li></ul></li><li><p>따라서 다음처럼 상수 객체에 대한 참조자 전달 방식을 추천 </p><table class="wysiwyg-macro" data-macro-name="code" data-macro-id="0c25f338-f036-4fff-a8aa-2816202af562" data-macro-schema-version="1" style="background-image: url(/plugins/servlet/confluence/placeholder/macro-heading?definition=e2NvZGV9&amp;locale=en_GB&amp;version=2); background-repeat: no-repeat;" data-macro-body-type="PLAIN_TEXT"><tr><td class="wysiwyg-macro-body"><pre>bool validateStudent(const Student&amp; s);</pre></td></tr></table><p> </p><ul><li>복사 손실 문제 사라짐</li><li>인자는 const이므로 변화로부터 안전</li></ul></li></ul><h3>단, 기본제공 타입 및 STL 반복자, 그리고 함수 객체 타입은 '값에 의한 전달'이 더 적절</h3>
  | <p>&nbsp;</p>
        <p>&nbsp;</p>         <h1>21. 함수에서 객체를 반환해야 할 경우에 참조자를 반환하려고 들지 말자</h1><h3>지역 스택 객체에 대한 포인터나 참조자를 반환하는 일, 혹은 힙에 할당된 객체에 대한 참조자를 반환하는 일, 또는 지역 정적 객체에 대한 포인터나 참조자를 반환하는 일은 그런 객체가 두 개 이상 필요해질 가능성이 있다면 절대로 하지 마세요.</h3><ul style="list-style-type: square;"><li>지역 스택 객체에 대한 포인터나 참조자를 반환하는 일을 하지 말 것<ul style="list-style-type: square;"><li>함수 내에서 생성된 지역 객체는 함수가 종료되자 마자 사라지기 때문</li></ul></li><li>혹은 힙에 할당된 객체에 대한 참조자를 반환하는 일을 하지 말 것<ul style="list-style-type: square;"><li>그러면 delete의 책임이 모호해진다</li></ul></li><li>또는 지역 정적 객체에 대한 포인터나 참조자를 반환하는 일을 하지 말 것<ul style="list-style-type: square;"><li>그러면 스레드 안정성 문제가 생기며 반환 식이 의도와 다르게 동작하는 경우가 생길 수 있다</li></ul></li><li>반환값이 복사된다는 것에 너무 거부감을 가질 필요는 없다<ul style="list-style-type: square;"><li>c++ 컴파일러가 최적화 해 줄테니 믿어보자</li><li>......왠지 여태껏 해왔던 것과는 조금 다른 뉘앙스같은데</li></ul></li></ul><p> </p><h1>22. 데이터 멤버가 선언될 곳은 private 영역임을 명심하자</h1><h3>데이터 멤버는 private 멤버로 선언합시다.</h3><ul style="list-style-type: square;"><li>이를 통해 클래스 제작자는 문법적으로 일관성 있는 데이터 접근 통로를 제공할 수 있고,<ul style="list-style-type: square;"><li>접근 방법은 모두 함수로 말들 것이므로</li></ul></li><li>필요에 따라서는 세밀한 접근 제어도 가능하며,<ul style="list-style-type: square;"><li>접근 방법이 함수로 제한되므로, 접근 불가, 읽기 전용, 읽기 쓰기 모두 허용 등을 모두 직접 구현할 수 있으므로</li></ul></li><li>클래스의 불변속성을 강화할 수 있을 뿐 아니라,<ul style="list-style-type: square;"><li>private 데이터 멤버로 선언해야만 캡슐화가 된다</li></ul></li><li>내부 구현의 융통성도 발휘할 수 있습니다.</li></ul><p> </p><h1>23. 멤버 함수보다는 비멤버 비프렌드 함수와 더 가까워지자</h1><h3>멤버 함수보다는 비멤버 비프렌드 함수를 자주 쓰도록 합시다. 캡슐화 정도가 높아지고, 패키징 유연성도 커지며, 기능적인 확장성도 늘어납니다.</h3><ul><li><p>캡슐화 정도가 높아진다</p><ul><li>비멤버 비프렌드 함수는 private 데이터 멤버에 접근하는 함수의 수를 늘리지 않기 때문</li></ul></li><li><p>패키징 유연성도 커진다</p><ul><li>반드시 사용해야 하는 핵심 기능들을 멤버함수로 만들어 하나의 헤더에 선언해 두고,</li><li>나머지 부가기능들을 동일 네임스페이스 내의 다른 헤더에 기능 별로 분류하여 비멤버 비프렌드 함수로 선언해 두면</li><li>=&gt; 사용자는 필수 헤더와 사용하고자 하는 기능이 포함된 헤더만 include하여 라이브러리를 사용할 수 있다</li></ul></li><li><p>기능적인 확장성도 늘어납니다.</p><ul><li>사용자가 기능 확장을 원하는 클래스와 동일한 네임스페이스 안에 편의를 위한 비멤버 비프렌드 함수를 추가로 정의해 넣을 수 있다</li></ul></li><li><p>예시 </p><table class="wysiwyg-macro" data-macro-name="code" data-macro-id="305db70c-27ab-404f-94a6-744b956909ee" data-macro-schema-version="1" style="background-image: url(/plugins/servlet/confluence/placeholder/macro-heading?definition=e2NvZGV9&amp;locale=en_GB&amp;version=2); background-repeat: no-repeat;" data-macro-body-type="PLAIN_TEXT"><tr><td class="wysiwyg-macro-body"><pre>class Example {
public:
    void doA() {}
    void doB() {}
    void doC() {}
    void doAll() {  // 이렇게 두지 말고
        doA();
        doB();
        doC();
    }
};
void doAll(Example &amp;ex) {  // 이렇게 밖으로
    ex.doA();
    ex.doB();
    ex.doC();
}</pre></td></tr></table></li></ul><h1>24. 타입 변환이 모든 매개변수에 대해 적용되어야 한다면 비멤버 함수를 선언하자</h1><h3>어떤 함수에 들어가는 모든 매개변수(this 포인터가 가리키는 객체도 포함해서)에 대해 타입 변환을 해 줄 필요가 있다면, 그 함수는 비멤버이어야 합니다.</h3><ul><li><p>예시 </p><table class="wysiwyg-macro" data-macro-name="code" data-macro-id="f4b0ae02-0107-45d5-afb7-4165b1d670ab" data-macro-schema-version="1" style="background-image: url(/plugins/servlet/confluence/placeholder/macro-heading?definition=e2NvZGV9&amp;locale=en_GB&amp;version=2); background-repeat: no-repeat;" data-macro-body-type="PLAIN_TEXT"><tr><td class="wysiwyg-macro-body"><pre>class Rational { ... };        // 정수형을 암시적으로 유리수로 변환. operator*이 없는 상태
 
const Rational operator*(const Rational&amp; lhs, const Rational&amp; rhs) // 비멤버 함수
{
    return Rational(lhs.numerator() * rhs.numerator(),
                lhs.denominator() * rhs.denominator());
}
 
Rational oneFourth(1, 4);
Rational result;
 
result = oneFourth * 2;        // 이 경우 멤버함수여도 자동 형변환
result = 2 * oneFourth;        // 비멤버 함수일때만 자동 형변환</pre></td></tr></table></li></ul><h1>25. 예외를 던지지 않는 swap에 대한 지원도 생각해 보자</h1><p>템플릿에 대한 내용이 있으므로, 템플릿 관련 내용을 따로 알아볼 것</p><ul style="list-style-type: square;"><li>기본 개념 : <a href="https://blockdmask.tistory.com/43">https://blockdmask.tistory.com/43</a></li><li>템플릿과 오버로드 : <a href="http://egloos.zum.com/sweeper/v/2998778">http://egloos.zum.com/sweeper/v/2998778</a></li></ul><h3>std::swap이 여러분의 타입에 대해 느리게 동작할 여지가 있다면 swap 멤버 함수를 제공합시다. 이 멤버 swap은 예외를 던지지 않도록 만듭시다.</h3><ul><li><p>예시 </p><table class="wysiwyg-macro" data-macro-name="code" data-macro-id="96dc80c1-2016-4b4f-97ab-87b06022a67f" data-macro-schema-version="1" style="background-image: url(/plugins/servlet/confluence/placeholder/macro-heading?definition=e2NvZGV9&amp;locale=en_GB&amp;version=2); background-repeat: no-repeat;" data-macro-body-type="PLAIN_TEXT"><tr><td class="wysiwyg-macro-body"><pre>class Widget {
public:
    ...
    void swap(Widget&amp; other) {
        using std::swap;            // std::swap을 이 함수 안으로 끌어올 수 있도록 만드는 문장
        
        swap(pImpl, other.pImpl);    // Widget을 맞바꾸기 위해, 각 Widget의 pImpl 포인터를 맞바꾼다
    }
    ...
private:
    WidgetImpl *pImpl;        // 실제 Widget을 구현한 클래스의 포인터
};</pre></td></tr></table><h3>+ 사용자 입장에서 swap을 호출할 때는, std::swap에 대한 using 선언을 넣어 준 후에 네임스페이스 한정 없이 swap을 호출합시다.</h3></li></ul><h3>멤버 swap을 제공했으면, 이 멤버를 호출하는 비멤버 swap(동일 네임스페이스)도 제공합니다. 클래스(템플릿이 아닌)에 대해서는, std::swap도 특수화해 둡시다.</h3><ul><li><p>예시 </p><table class="wysiwyg-macro" data-macro-name="code" data-macro-id="d2f54be0-c0e1-49b7-8f42-969630e4ebc3" data-macro-schema-version="1" style="background-image: url(/plugins/servlet/confluence/placeholder/macro-heading?definition=e2NvZGV9&amp;locale=en_GB&amp;version=2); background-repeat: no-repeat;" data-macro-body-type="PLAIN_TEXT"><tr><td class="wysiwyg-macro-body"><pre>// Widget클래스가 템플릿이 아닌 경우에만 std::swap을 특수화 할 것
// 왜냐하면 C++에서 함수의 부분 특수화를 지원하지 않기 때문
namespace std {
    template&lt;&gt;            // std::swap의 특수화 버전
    void swap&lt;Widget>(Widget&amp; a, Widget&amp; b)
    {
        a.swap(b);        // Widget을 맞바꾸기 위해,
    }                    // swap 멤버 함수를 호출합니다.
}
 
 

// Widget클래스가 클래스 템플릿인 경우
// std 네임 스페이스에는 어떤 것이라도 새로 '추가'할 수 없기 때문에 다음처럼 해야 함
namespace WidgetStuff {
    template &lt;typename T>
    class Widget { ... };
    ...
    template &lt;typename T>
    void swap(Widget&lt;T>&amp; a, Widget&lt;T>&amp; b)
    {
        a.swap(b);
    }
}

</pre></td></tr></table><h3>+<span style="color: rgb(0,0,0);">사용자 정의 타입에 대한 std 템플릿을 완전 특수화하는 것은 가능합니다. 그러나 std에 어떤 것이라도 새로 '추가'하려고 들지는 마십시오</span></h3></li></ul><h1>26. 변수 정의는 늦출 수 있는 데까지 늦추는 근성을 발휘하자</h1><h3>변수 정의는 늦출 수 있을 때까지 늦춥시다. 프로그램이 더 깔끔해지며 효율도 좋아집니다.</h3><ul><li><p>예시 코드 </p><ul><li><pre>&quot;encrypted&quot; 변수를 너무 일찍 정의해 버렸다</pre><table class="wysiwyg-macro" data-macro-name="code" data-macro-id="4036c0fe-551e-4896-8186-e8e64425500c" data-macro-schema-version="1" style="background-image: url(/plugins/servlet/confluence/placeholder/macro-heading?definition=e2NvZGV9&amp;locale=en_GB&amp;version=2); background-repeat: no-repeat;" data-macro-body-type="PLAIN_TEXT"><tr><td class="wysiwyg-macro-body"><pre>std::string encryptPassword(const std::string&amp; password)
{
    using namespace std;
    
    string encrypted;
    
    if (password.length() &lt; MinimumPasswordLength) {
        throw logic_error("Password is too short");
    }
    ...                    // 주어진 비밀번호를 암호화하여 encrypted
                        // 변수에 넣는 데 필요한 일들을 여기서 합니다.
    return encrypted;
}
 
// 이 경우 비밀번호의 길이가 짧아 예외를 던지게 되면
// 쓸데없이 string을 생성 &amp; 파괴 하게 됩니다.</pre></td></tr></table></li><li><p>encrypted 정의는 미뤘으나, 아직 비효율적</p><table class="wysiwyg-macro" data-macro-name="code" data-macro-id="be3ee6d5-1a40-4a21-83ae-5ec5d0f27827" data-macro-schema-version="1" style="background-image: url(/plugins/servlet/confluence/placeholder/macro-heading?definition=e2NvZGV9&amp;locale=en_GB&amp;version=2); background-repeat: no-repeat;" data-macro-body-type="PLAIN_TEXT"><tr><td class="wysiwyg-macro-body"><pre>std::string encryptPassword(const std::string&amp; password)
{
    ...                        // 길이를 점검하는 부분은 똑같으므로 생략
    
    std::string encrypted;    // 기본 생성자에 의해 만들어지는 encrypted
    encrypted = password;    // encrypted에 password를 대입
    
    encrypt(encrypted);
    return encrypted;
}
 
// 이 경우 불필요한 기본 생성자가 호출</pre></td></tr></table></li><li><p>모범 답안</p><table class="wysiwyg-macro" data-macro-name="code" data-macro-id="abe7657e-cdfe-46ed-b0ed-2bf463371071" data-macro-schema-version="1" style="background-image: url(/plugins/servlet/confluence/placeholder/macro-heading?definition=e2NvZGV9&amp;locale=en_GB&amp;version=2); background-repeat: no-repeat;" data-macro-body-type="PLAIN_TEXT"><tr><td class="wysiwyg-macro-body"><pre>std::string encryptPassword(const std::string&amp; password)
{
    ...                                    // 길이를 점검
    
    std::string encrypted(password);    // 변수를 정의함과 동시에 초기화
                                        // 이때 복사 생성자가 쓰임
    encrypt(encrypted);
    return encrypted;
}
 
 

</pre></td></tr></table></li><li><p>루프에 대해서는 어떻게?</p><table class="wysiwyg-macro" data-macro-name="code" data-macro-id="692dfa31-bd63-42e6-a55c-32d490672491" data-macro-schema-version="1" style="background-image: url(/plugins/servlet/confluence/placeholder/macro-heading?definition=e2NvZGV9&amp;locale=en_GB&amp;version=2); background-repeat: no-repeat;" data-macro-body-type="PLAIN_TEXT"><tr><td class="wysiwyg-macro-body"><pre>// A 방법: 루프 바깥쪽에 정의
Widget w;
for (int i = 0; i &lt; n; ++i) {
    w = i에 따라 달라지는 값;
    ...
}
 
// B 방법: 루프 안쪽에 정의
for (int i = 0; i &lt; n; ++i) {
    Widget w(i에 따라 달라지는 값);
    ...
}</pre></td></tr></table><p> </p><ul><li><p>A 방법: 생성자 1번 + 소멸자 1번 + 대입 n번</p><ul><li><p>대입에 들어가는 비용이 생성자-소멸자 쌍보다 적게 나오는 경우에는 A 방법이 효율이 좋음</p></li><li><p>프로그램의 이해도와 유지보수성이 역으로 안 좋아질 수도 있음</p></li></ul></li><li><p>B 방법: 생성자 n번 + 소멸자 n번</p><ul><li><p>전체 코드에서 수행 성능에 민감한 부분을 건드리는 중이 아니라면 B로 갈 것</p></li></ul></li></ul></li></ul></li></ul><h1>27. 캐스팅은 절약, 또 절약! 잊지 말자</h1><h3>다른 방법이 가능하다면 캐스팅은 피하십시오. 특히 수행 성능에 민감한 코드에서 dynamic_cast는 몇 번이고 다시 생각하십시오. 설계 중에 캐스팅이 필요해졌다면, 캐스팅을 쓰지 않는 다른 방법을 시도해 보십시오.</h3><ul><li><p>캐스팅 스타일</p><ul><li>c<ul><li><p>(T) 표현식 &lt;=&gt; T(표현식)</p></li></ul></li><li>c++<ul><li>const_cast, dynamic_cast, reinterpret_cast, static_cast</li></ul></li></ul></li><li>캐스팅은 공짜가 아니다<ul><li>특히 dynamic_cast는 굉장히 느리다</li><li>c보단 c++ 스타일의 캐스팅이 낫다<ul><li>발견하기 쉽고, 의도한 설계가 쉽게 드러난다</li></ul></li></ul></li></ul><h1>28. 내부에서 사용하는 객체에 대한 &quot;핸들&quot;을 반환하는 코드는 되도록 피하자</h1><h3>어떤 객체의 내부요소에 대한 핸들(참조자, 포인터, 반복자)을 반환하는 것은 되도록 피하세요. 캡슐화 정도를 높이고, 상수 멤버 함수가 객체의 상수성을 유지한 채로 동작할 수 있도록 하며, 무효참조 핸들이 생기는 경우를 최소화할 수 있습니다.</h3><ul><li><p>유의할 점</p><ul><li><p>클래스 데이터 멤버를 숨기더라도 그 멤버의 참조자를 반환하는 함수들의 최대 접근도에 따라 캡슐화 정도가 결정된다</p></li><li><p>어떤 객체에서 호출한 상수 멤버 함수의 참조자 반환 값의 실제 데이터가 그 객체의 바깥에 저장되어 있다면,</p><ul><li><p>이 함수의 호출부에서 그 데이터의 수정이 가능</p></li></ul></li><li><p>이는 참조자 뿐만 아니라 포인터나 반복자에도 해당하는 얘기</p></li></ul></li><li><p>무효참조 핸들?</p><table class="wysiwyg-macro" data-macro-name="code" data-macro-id="0ee5e57d-a641-4098-9942-dc67bfc59568" data-macro-schema-version="1" style="background-image: url(/plugins/servlet/confluence/placeholder/macro-heading?definition=e2NvZGV9&amp;locale=en_GB&amp;version=2); background-repeat: no-repeat;" data-macro-body-type="PLAIN_TEXT"><tr><td class="wysiwyg-macro-body"><pre>class Rectangle {
public:
    ...
    // 객체 내부의 핸들(참조자)을 반환
    const Point&amp; upperLeft(void) const { return pData->ulhc; }
    const Point&amp; lowerRight(void) const { return pData->lrhc; }
    ...
};
 
class GUIObject { ... };
 
const Rectangle boundingBox(const GUIObject&amp; obj); // Rectangle 객체를 값으로 반환
 
GUIObject *pgo; // pgo를 써서 임의의 GUIObject를 가리킴


...

// pgo가 가리키는 GUIObject의 사각 테두리 영역으로부터 좌측 상단 꼭짓점의 포인터를 얻는다
const Point *pUpperLeft =
    &amp;(boundingBox(*pgo).upperLeft());
    
// 바로 위의 문장이 끝날 때,
// pUpperLeft포인터가 가리키는 Point객체는 boundingBox함수의 반환값인 임시 Rectangle객체가 소멸되면서 함께 소멸되어 버린다!

</pre></td></tr></table></li></ul><h1>29. 예외 안전성이 확보되는 그날 위해 싸우고 또 싸우자!</h1><h3>예외 안전성을 갖춘 함수는 실행 중 예외가 발생되더라도 자원을 누출시키지 않으며 자료구조를 더럽힌 채로 내버려 두지 않습니다. 이런 함수들이 제공할 수 있는 예외 안전성 보장은 기본적인 보장, 강력한 보장, 예외 금지 보장이 있습니다.</h3><ul><li><p>예외 안정성</p><ul><li><span style="color: rgb(32,31,32);">기본적인 보장(basic guarantee)</span><ul><li><span style="color: rgb(32,31,32);">함수 동작 중에 예외가 발생하면, 실행 중인 프로그램에 관련된 모든 것들을 유효한 상태로 유지하겠다는 보장</span></li><li><span style="color: rgb(32,31,32);">모든 객체의 상태는 내부적으로 일관성을 유지하고 있다</span></li><li><span style="color: rgb(32,31,32);">그러나 객체 각각의 상태가 일관성이 유지될 뿐이지, 프로그램 전체의 논리나 상태가 일관성을 유지하는 것을 보장하진 않음</span></li></ul></li><li><span style="color: rgb(32,31,32);">강력한 보장(strong guarantee)</span><ul><li><span style="color: rgb(32,31,32);">함수 동작 중에 예외가 발생하면, 프로그램의 상태를 절대로 변경하지 않겠다는 보장</span></li><li><span style="color: rgb(32,31,32);">즉, 함수의 동작이 원자적(atomic)</span></li></ul></li><li><span style="color: rgb(32,31,32);">예외불가 보장(nothrow guarantee)</span><ul><li><span style="color: rgb(32,31,32);">예외를 절대로 던지지 않겠다는 보장</span></li></ul></li></ul></li><li><span style="color: rgb(32,31,32);">예외 안정성을 갖춘 함수는 위 3가지 보장 중 하나를 반드시 제공해야한다.</span><ul><li><span style="color: rgb(32,31,32);">현실적으로 예외불가 보장은 쉽지 않으므로, 기본적인 보장과 강력한 보장중 한 가지를 제공<br /></span></li></ul></li></ul><h1>30. 인라인 함수는 미주알고주알 따져서 이해해 두자</h1><h3>함수 인라인은 작고, 자주 호출되는 함수에 대해서만 하는 것으로 묶어둡시다. 이렇게 하면 디버깅 및 라이브러리이 바이너리 업그레이드가 용이해지고, 자칫 생길 수 있는 코드 부풀림 현상이 최소화되며, 프로그램의 속력이 더 빨라질 수 있는 여지가 최고로 많아집니다.</h3><ul><li><p>인라인 함수</p><ul><li><p>장점</p><ul><li>함수처럼 보이고</li><li>매크로보다 안전</li><li>함수 호출 오버헤드가 없으며</li><li>컴파일러가 문맥별 최적화하기에 용이</li></ul></li><li>단점<ul><li><p>obj의 크기가 커짐</p><ul><li><p>프로그램의 크기가 커지고</p></li><li><p>페이징 횟수가 늘어나고</p></li><li><p>캐시 적중률이 감소할 것</p></li></ul></li></ul></li></ul></li><li>생성자와 소멸자는 인라인으로 만들기에 그리 좋지 않은 함수<ul><li>생성자나 소멸자 내에는 부모 클래스의 생성자나 소멸자, 그리고 멤버 객체들의 생성자나 소멸자를 호출하는 코드가 포함되기 때문<ul><li>따라서 생성자와 소멸자는 크기가 클 가능성이 높다</li></ul></li></ul></li></ul><p> </p>
        <p>&nbsp;</p>
<!--EndFragment-->
</body>
</html>
    </body>
</html>