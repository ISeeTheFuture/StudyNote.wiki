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

<p>&nbsp;</p>         <h1>11. operator=에서는 자기대입에 대한 처리가 빠지지 않도록 하자</h1><h3>operator=을 구현할 때, 어떤 객체가 그 자신에 대입되는 경우를 제대로 처리하도록 만듭시다.</h3><ul><li><p>원본 객체와 복사대상 객체의 주소를 비교해도 되고, 문장의 순서를 적절히 조정할 수도 있으며, 복사 후 맞바꾸기 기법을 써도 됩니다.</p></li><li>왜 그래야 하는가?<ul><li><p>자기 대입의 문제 </p><table class="wysiwyg-macro" data-macro-name="code" data-macro-id="201ae78b-098e-4121-87fe-0807cd3ee74c" data-macro-schema-version="1" style="background-image: url(/plugins/servlet/confluence/placeholder/macro-heading?definition=e2NvZGV9&amp;locale=en_GB&amp;version=2); background-repeat: no-repeat;" data-macro-body-type="PLAIN_TEXT"><tr><td class="wysiwyg-macro-body"><pre>class Widget { ... };
--
Widget w;
...
w = w;</pre></td></tr></table><ul><li>문제가 있어 보이지만, 위 코드는 컴파일 실패하지 않는다</li><li>그 말은 <strong>누구나 실수할 수 있다</strong>는 의미</li></ul></li></ul></li><li><p>복사 후 맞바꾸기 기법?</p><table class="wysiwyg-macro" data-macro-name="code" data-macro-id="6bc56390-760f-4d44-be8f-da94357eaf84" data-macro-schema-version="1" style="background-image: url(/plugins/servlet/confluence/placeholder/macro-heading?definition=e2NvZGV9&amp;locale=en_GB&amp;version=2); background-repeat: no-repeat;" data-macro-body-type="PLAIN_TEXT"><tr><td class="wysiwyg-macro-body"><pre>class Widget {
...
void swap(Widget &amp;rhs);    // *this의 데이터 및 rhs이 데이터를 맞바꾸기
...
};
 
Widget&amp; Widget::operator=(const Widget&amp; rhs)
{
Widget temp(rhs);        // rhs의 데이터에 대해 사본을 생성
swap(temp);                // *this의 데이터를 그 사본의 것과 맞바꾸기
return *this;
}
 
Widget&amp; Widget::operator=(Widget rhs)    // rhs는 넘어온 원래 객체의 사본(값에 의한 전달)
{
swap(rhs);                            // *this의 데이터를 이 사본의 데이터와 맞바꾸기
return *this;
}
 
</pre></td></tr></table></li></ul><h3>두 개 이상의 객체에 대해 동작하는 함수가 있다면, 이 함수에 넘겨지는 객체들이 사실 같은 객체인 경우에 정확하게 동작하는지 확인해 보세요.</h3><h1>12. 객체의 모든 부분을 빠짐없이 복사하자</h1><h3>객체 복사 함수는 주어진 객체의 모든 데이터 멤버 및 모든 기본 클래스 부분을 빠뜨리지 말고 복사해야 합니다.</h3><ul><li><p>복사 생성자와 복사 대입 연산자는 비슷한 기능을 수행하게 될 텐데, 코드 중복을 피한다고 한쪽에서 다른 쪽을 호출하도록 하는 행위는 절대로 해선 안됨</p><ul><li><span style="color: rgb(32,31,32);">복사 생성자는 '초기화', 복사 대입 연산자는 '대입'의 기능을 수행하기 때문</span></li><li><span style="color: rgb(32,31,32);"><span style="color: rgb(32,31,32);">복사 생성자는 초기화리스트를 활용하기 때문에 한쪽에서 다른 쪽을 호출하는 건 안된다</span></span></li></ul></li><li><p><span style="color: rgb(32,31,32);"><span style="color: rgb(32,31,32);"><span style="color: rgb(32,31,32);">겹치는 부분이 많다면 그 대신, <strong>제 3의 함수로 빼서 호출 하는 방식</strong>으로 구현할 것 </span></span></span></p><table class="wysiwyg-macro" data-macro-name="code" data-macro-id="81e6e72e-4ac9-4e46-98c6-03008f992919" data-macro-schema-version="1" style="background-image: url(/plugins/servlet/confluence/placeholder/macro-heading?definition=e2NvZGV9&amp;locale=en_GB&amp;version=2); background-repeat: no-repeat;" data-macro-body-type="PLAIN_TEXT"><tr><td class="wysiwyg-macro-body"><pre>PriorityCustomer::PriorityCustomer(const PriorityCustomer&amp; rhs)
:priority(rhs.priority), Customer(rhs) // 부모 복사 생성자 호출 ( 초기화 리스트 )
{
logCall("PriorityCustomer copy construcor");
}
 
PriorityCustomer&amp; PriorityCustomer::operator=(const PriorityCustomer&amp; rhs)
{
logCall("PriorityCustomer copy assignment operator");
priority = rhs.priority;
Customer::operator=(rhs); // 부모 복사 대입 연산자 호출
return *this;
}</pre></td></tr></table><p><span style="color: rgb(32,31,32);"> </span></p><p> </p></li></ul><p> </p><h1>13. 자원 관리에는 객체가 그만</h1><h3>자원 누출을 막기 위해, 생성자 안에서 자원을 획득하고 소멸자에서 그것을 해제하는 RAII(Resource Acquisition Is Initialization)객체를 사용합시다.</h3><ul><li><p>RAII?</p><ul><li><p>디자인 패턴</p><ul><li><strong>리소스 획득은 초기화다</strong></li><li><p>획득한 자원은 가능한 빨리 해당 자원을 관리하는 객체에 넘겨줄 것</p></li></ul></li><li>스택에 할당된 메모리는 자동으로 해제된다는 것을 이용한 디자인 패턴</li></ul></li><li>tr1::shared_ptr(c++ 11부터는 std::shared_ptr), auto_ptr(c++11 부터는 deprecated, 대체제 : std::unique_ptr)가 RAII로 구현되어 있다.<ul><li>shared_ptr이 복사 시의 동작이 직관적이기 때문에 대게 낫다</li><li>auto_ptr은 복사되는 원본 객체를 null로 만든다</li><li>단, 이 두 포인터는 소멸자 내부에서 delete[]가 아니라 delete를 사용하므로, 동적으로 할당한 배열에 대해서 사용하지 말 것</li></ul></li></ul><p> </p><h1>14. 자원 관리 클래스의 복사 동작에 대해 진지하게 고찰하자</h1><h3>실제 자원을 직접 접근해야 하는 기존 API들도 많기 때문에, RAII클래스를 만들 때는 그 클래스가 관리하는 자원을 얻을 수 있는 방법을 열어 주어야 합니다.</h3><ul><li><p>auto_ptr과 shared_ptr은 힙에 생성되는 객체를 처리할 수 있는 스마트 포인터</p><ul><li>만약 힙에 생성되지 않는 자원은 어떻게 처리?<ul><li>예) 뮤텍스의 lock. 잠금 해제가 필요</li><li><p>이 때는 RAII를 적용한 클래스를 만들어야 할 것 </p><table class="wysiwyg-macro" data-macro-name="code" data-macro-id="1ba8751a-3bd2-41c1-a7d5-f743eb483fa8" data-macro-schema-version="1" style="background-image: url(/plugins/servlet/confluence/placeholder/macro-heading?definition=e2NvZGV9&amp;locale=en_GB&amp;version=2); background-repeat: no-repeat;" data-macro-body-type="PLAIN_TEXT"><tr><td class="wysiwyg-macro-body"><pre>class Lock{
public:
explicit Lock(Mutex* pm) : mutexPtr(pm)
{
lock(mutexPtr);
}
~Lock()
{
unlock(mutexPtr);
}
 
private:
Mutex *mutexPtr;
}</pre></td></tr></table></li><li>위 RAII 객체가 복사할 때는 어떻게 처리?<ul><li>복사 금지</li><li><p>관리하는 자원에 대한 참조 카운팅 수행 </p><table class="wysiwyg-macro" data-macro-name="code" data-macro-id="87beeb7f-4603-40fc-9bc1-ce1db42363ad" data-macro-schema-version="1" style="background-image: url(/plugins/servlet/confluence/placeholder/macro-heading?definition=e2NvZGV9&amp;locale=en_GB&amp;version=2); background-repeat: no-repeat;" data-macro-body-type="PLAIN_TEXT"><tr><td class="wysiwyg-macro-body"><pre>class Lock{
public:
explicit Lock(Mutex *pm) : mutexPtr(pm, unlock)
{
lock(mutexPtr.get());
}
 
private:
std::shared_ptr&lt;Mutex> mutexPtr;
}</pre></td></tr></table></li><li>관리하고 있는 자원을 deep copy</li><li>관리하고 있는 자원의 소유권을 옮김<ul><li>auto_ptr 처럼<br /><ul><li>c++11 이후면 std:unique_ptr 활용</li></ul></li></ul></li></ul></li></ul></li></ul></li></ul><p> </p><h1>15. 자원 관리 클래스에서 관리되는 자원은 외부에서 접근할 수 있도록 하자</h1><h3>실제 자원을 직접 접근해야 하는 기존 API들도 많기 때문에, RAII클래스를 만들 때는 그 클래스가 관리하는 자원을 얻을 수 있는 방법을 열어 주어야 합니다</h3><ul style="list-style-type: square;"><li><p>RAII 객체에서 직접 실제 자원으로 변환할 방법이 필요</p><ul style="list-style-type: square;"><li>명시적 변환<ul style="list-style-type: square;"><li>get()과 같은 함수로 자원의 포인터를 얻을 수 있도록 한다</li></ul></li><li>암시적 변환<ul style="list-style-type: square;"><li>-&gt;와 *의 연산자 오버로딩으로 자원에 접근하도록 만들거나 암시적 변환 함수를 직접 제공</li></ul></li></ul></li></ul><p> </p><h3>자원 접근은 명시적 변환 혹은 암시적 변환을 통해 가능합니다. 안전성만 따지면 명시적 변환이 대체적으로 더 낫지만, 고객 편의성을 놓고 보면 암시적 변환이 괜찮습니다.</h3><h1>16. new 및 delete를 사용할 때는 형태를 반드시 맞추자</h1><h3>new 표현식에 []를 썼으면, 대응되는 delete 표현식에도 []를 써야 합니다. 마찬가지로 new 표현식에 []를 안 썼으면, 대응되는 delete 표현식에도 []를 쓰지 말아야 합니다</h3><ul><li><p>[ ]를 사용해 배열 요소로 할당했다면, 당연히 삭제도 배열 단위로 삭제해야 한다</p><ul><li>당연한 말 같지만, 누구나 실수할 수 있다</li></ul></li><li>실수의 여지를 줄이려면,<ul><li>배열 타입은 typedef로 만들지 않는 것이 좋다</li><li>string이나 vector 같은 좋은 클래스 템플릿이 있어서 잘 활용하면 동적 할당 배열이 필요해질 경우는 거의 없을 것<ul><li><strong>vector&lt;string&gt;</strong></li></ul></li></ul></li></ul><h1>17. new로 생성한 객체를 스마트 포인터에 저장하는 코드는 별도의 한 문장으로 만들자</h1><h3>new로 생성한 객체를 스마트 포인터로 넣는 코드는 별도의 한 문장으로 만듭시다. 이것이 안 되어 있으면, 예외가 발생될 때 디버깅하기 힘든 자원 누출이 초래될 수 있습니다.</h3><ul><li><p>다음 코드는 컴파일 된다 </p><table class="wysiwyg-macro" data-macro-name="code" data-macro-id="2bd90e00-2fc4-4ad9-b923-eabec6e4efa9" data-macro-schema-version="1" style="background-image: url(/plugins/servlet/confluence/placeholder/macro-heading?definition=e2NvZGV9&amp;locale=en_GB&amp;version=2); background-repeat: no-repeat;" data-macro-body-type="PLAIN_TEXT"><tr><td class="wysiwyg-macro-body"><pre>processWidget(shared_ptr&lt;Widget>(new Widget), getPriority());</pre></td></tr></table></li><li><p>그러나 다음 코드는 컴파일 실패 </p><table class="wysiwyg-macro" data-macro-name="code" data-macro-id="47e7e3b2-ad51-4374-a3f7-4065fca467db" data-macro-schema-version="1" style="background-image: url(/plugins/servlet/confluence/placeholder/macro-heading?definition=e2NvZGV9&amp;locale=en_GB&amp;version=2); background-repeat: no-repeat;" data-macro-body-type="PLAIN_TEXT"><tr><td class="wysiwyg-macro-body"><pre>void processWidget(std::shared_ptr&lt;Widget> pw, int priority);
// 호출
processWidget(new Widget, getPriority());</pre></td></tr></table><p> </p><ul><li>shared_ptr의 생성자는 explicit 키워드가 선언되어 있기 때문</li></ul></li><li>주의할 점<ul><li>컴파일러마다 함수 인자에 대한 연산 순서가 다르다</li><li>new Widget과 shared_ptr에 저장되는 사이에 getPriority()를 호출하던 도중 예외가 발생할 수 있음<ul><li>문제가 발생할 경우 디버깅도 굉장히 힘들다</li></ul></li></ul></li><li><p>따라서 다음 처럼 스마트 포인터에 객체를 저장하는 부분은 별도의 문장으로 만들 것 </p><table class="wysiwyg-macro" data-macro-name="code" data-macro-id="78e334dc-fe85-4d0d-93a8-d61a5a385358" data-macro-schema-version="1" style="background-image: url(/plugins/servlet/confluence/placeholder/macro-heading?definition=e2NvZGV9&amp;locale=en_GB&amp;version=2); background-repeat: no-repeat;" data-macro-body-type="PLAIN_TEXT"><tr><td class="wysiwyg-macro-body"><pre>std::shared_ptr&lt;Widget> pw(new Widget);
processWidget(pw, getPriority());</pre></td></tr></table></li><li><p>추가 예시 참고</p><table class="wysiwyg-macro" data-macro-name="code" data-macro-id="18f09813-01fa-46da-89e5-2ea611818648" data-macro-schema-version="1" style="background-image: url(/plugins/servlet/confluence/placeholder/macro-heading?definition=e2NvZGV9&amp;locale=en_GB&amp;version=2); background-repeat: no-repeat;" data-macro-body-type="PLAIN_TEXT"><tr><td class="wysiwyg-macro-body"><pre>// Function parameter pass by value involves copy initialization, not direct initialization.
class Example {
public:
Example() {}
explicit Example(const Example&amp; ex) {}
Example&amp; operator=(const Example&amp; ex) {}
};
void test(Example ex) {}
int main() {
Example ex;
test(Example());  // compile error! // means "Example test(Example)::ex = Example();"
test(ex);         // compile error! // means "Example test(Example)::ex = main()::ex;"
return 0;
}</pre></td></tr></table><p> </p><ul><li>함수 매개변수로 pass by value를 할 때는 direct-initialization이 아니라 copy-initialization으로 인식됨</li><li>따라서 위와 같이 compile error 발생</li></ul></li></ul><h1>18. 인터페이스 설계는 제대로 쓰기엔 쉽게, 엉터리로 쓰기엔 어렵게 하자</h1><h3>좋은 인터페이스는 제대로 쓰기엔 쉬우며 엉터리로 쓰기엔 어렵습니다. 인터페이스를 만들 때는 이 특성을 지닐 수 있도록 고민하고 또 고민합시다.</h3><ul><li><p>코드 예시 </p><table class="wysiwyg-macro" data-macro-name="code" data-macro-id="cdc2131a-bd39-42be-ad72-3a1319d03c6e" data-macro-schema-version="1" style="background-image: url(/plugins/servlet/confluence/placeholder/macro-heading?definition=e2NvZGV9&amp;locale=en_GB&amp;version=2); background-repeat: no-repeat;" data-macro-body-type="PLAIN_TEXT"><tr><td class="wysiwyg-macro-body"><pre>class BadDate {
public:
BadDate(int month, int day, int year);
};
 
class Month {
public:
static Month Jan;    // Incorrect!
static const Month&amp; Feb() {    // Case 1
static Month m(2);
return m;
}
static Month Mar() { return Month(3); }    // Case 2
private:
explicit Month(int m)
: month(m) {}
int month;
};
 
Month Month::Jan(1);
struct Day {
explicit Day(int d)
: day(d) {}
int day;
};
struct Year {
explicit Year(int y)
: year(y) {}
int year;
};
class Date {
public:
Date(Month month, Day day, Year year);
};
int main() {
BadDate badDate(1996, 2, 2);    // mistake of user!
Date date(Month::Feb(), Day(2), Year(1996));
}</pre></td></tr></table><p> </p><ul><li>BadDate에서 실수의 여지<ul><li><span style="color: rgb(32,31,32);">BadDate처럼 날짜를 int로만 받으면</span><ul><li><span style="color: rgb(32,31,32);">사용자의 실수로 인해 parameter의 순서가 바뀌는 일이 생길 수 있음</span></li><li><span style="color: rgb(32,31,32);">따라서 사용자가 명시적으로 타입을 지정하도록 강제한다면</span><ul><li><strong><span style="color: rgb(32,31,32);">컴파일 타임에 실수를 알 수 있다</span></strong></li></ul></li></ul></li></ul></li><li>Month 클래스 <br /><ul><li>BadDate에서 개선하여, 각각 Month, Day, Year에 해당하는 클래스(혹은 구조체)를 만들고, 생성자를 explicit으로 만들었다<ul><li>사용자가 Year(1996)과 같이 타입과 값을 함께 명시하도록 함으로서 실수를 방지</li></ul></li><li>더 나아가 사용자에게 유효값만을 강제하고 싶을 경우,<ul><li>유효한 Month의 집합을 미리 정의<ul><li>단, static으로 객체들의 집합을 미리 정의해 놓으면 안됨<ul><li>비지역 정적 객체의 초기화 순서를 예측할 수 없기 때문</li></ul></li></ul></li></ul></li><li>Case 1의 경우<ul><li>집합 객체를 읽기만 했을 경우 새로운 객체 생성를 막기 위해서 사용</li><li>이 때 비지역 정적 객체의 초기화 여부를 check하기 위한 코드가 함수 처음에 들어가므로 이에 따른 overload가 있다는 점은 염두에 둘 것</li><li>또한 멀티쓰레드 환경에서 동기화문제가 발생하지 않을 경우에만 사용가능</li></ul></li><li>Case 2가 좀 더 범용적</li></ul></li></ul></li></ul><h3>주의할 점</h3><ul style="list-style-type: square;"><li>교차 DLL 문제 (cross-DLL problem)<ul style="list-style-type: square;"><li>참고 링크 : <a href="https://stackoverflow.com/questions/443147/c-mix-new-delete-between-libs">https://stackoverflow.com/questions/443147/c-mix-new-delete-between-libs</a></li></ul></li></ul><p> </p><h1>19. 클래스 설계는 타입 설계와 똑같이 취급하자</h1><h3>클래스 설계는 타입 설계입니다. 새로운 타입을 정의하기 전에, 이번 항목에 나온 모든 고려사항을 빠짐없이 점검해 보십시오.</h3><ul><li><p>새로 정의한 타입의 객체 생성 및 소멸은 어떻게 이루어져야 하는가?</p><ul><li>이 부분에 따라 클래스의 생성자 및 소멸자의 설계가 변겸됨</li><li><span>메모리 할당 함수(new, delete) 를 직접 작성할 경우에는 이들 함수의 설계에도 영향을 줌</span></li></ul></li><li><p>객체 초기화는 객체 대입과 어떻게 달라야 하는가?</p><ul><li><span> 생성자와 대입 연산자의 동작 및 둘 사이의 차이점을 결정짓는 요소</span></li></ul></li><li><p>새로운 타입으로 만든 객체가 값에 의해 전달되는 경우에 어떤 의미를 줄 것인가?</p><ul><li>어떤 타입에 대해서 값에 의한 전달을 구현하는 쪽은 복사 생성자인데, 해당 부분에 대한 설계를 어떻게 했느냐는 의미</li></ul></li><li><p>새로운 타입이 가질 수 있는 적법한 값에 대한 제약은 무엇으로 잡을 것인가?</p><ul><li><p>특정 클래스의 데이터 멤버는 몇 가지 값 조합에만 유효하거나, 반대로 특정 값에 대해서는 유효하지 않을 수 있다</p></li><li><p>이러한 특징은 클래스의 불변속성(invariant)이라고 함</p><ul><li><p>클래스 차원에서 일관성 있게 지켜주어야 한다</p></li></ul></li><li><p>예시 </p><table class="wysiwyg-macro" data-macro-name="code" data-macro-id="15a4c518-3c52-4324-b7ed-13ce930ef6a0" data-macro-schema-version="1" style="background-image: url(/plugins/servlet/confluence/placeholder/macro-heading?definition=e2NvZGV9&amp;locale=en_GB&amp;version=2); background-repeat: no-repeat;" data-macro-body-type="PLAIN_TEXT"><tr><td class="wysiwyg-macro-body"><pre>class Rational
{
public:
Rational(int n = 0, int d = 1);
~Rational();
 
public:
void setDenominator(int d)
{
d == 0 ? error_msg("zero divide") : denominator = d;
}
 
 
private:
int numerator, denominator;
};</pre></td></tr></table><ul><li>denominator가 0이 되지 못하도록 막았다</li></ul></li></ul></li><li><p>기존의 클래스 상속 계통망(inheritance graph)에 맞출 것인가?</p><ul><li><p>이미 있는 클래스로부터 상속시킨다고 하면, 당연히 해당 부모 클래스에 의해 제약을 받게 됨</p><ul><li><p>특히 멤버 함수의 가상, 비가상 여부는 가장 큰 요인</p></li></ul></li><li><p>반대로 해당 클래스를 부모 클래스로써 다른 클래스에 상속 시킬 목적으로 설계한다면, 어떤 함수를 가상화 할지도 중요한 결정 요인</p></li></ul></li><li><p>어떤 종류의 타입 변환을 허용할 것인가?</p><ul><li><p>암시적(implicitly) 변환을 허용?</p><ul><li><p>operator T2 와 같은 함수를 따로 준비하던가, 비명시 호출 생성자를 T2의 멤버로 만들어야 함</p></li></ul></li><li><p>명시적(explicit) 타입 변환만 허용?</p><ul><li><p>해당 변환을 맡는 별도 이름의 함수를 만들되 타입 변환 연산자 ( 인자 하나로 호출되는 ) 혹은 비명시호출 생성자는 만들지 말아야 함</p></li></ul></li></ul></li><li><p>어떤 연산자와 함수를 두어야 의미가 있을까?</p><ul><li>클래스 멤버 함수의 목적이 여기서 결정</li></ul></li><li><p>표준 함수들 중 어떤 것을 허용하지 말 것인가?</p></li><li><p>새로운 타입의 멤버에 대한 접근권한을 어느 쪽에 줄 것인가?</p><ul><li>어떤 클래스 멤버를 public, protected, private 영역에 둘 것인가를 결정</li><li>또한 프렌드 함수 및 클래스, 중첩 클래스에 대한 결정에도 영향</li></ul></li><li><p>'선언되지 않은 인터페이스'로 무엇을 둘 것인가?</p><ul><li><p>새로 만들 타입이 제공할 보장이 어떤 종류인지</p></li><li><p>보장하겠다고 선택할 수 있는 후보</p><ul><li><p>수행 성능 및 예외 안전성, 자원 사용</p></li></ul></li><li>보장을 결정하면 그에 맞는 제약도 같이 결정된다</li></ul></li><li><p>새로 만드는 타입이 얼마나 일반적인가?</p><ul><li><span>단순히 다른 클래스 하나가 아니라 동일 계열의 타입군 전체를 정의해야 하는 상황이라면,<br /></span>=&gt; 새로운 클래스가 아닌 새로운 클래스 템플릿을 정의해야 한다.</li></ul></li><li><p>정말로 꼭 필요한 타입인가?</p><ul><li>단순히 비멤버 함수를 새롭게 정의하거나, 템플릿을 몇 개 더 정의해서 해결된다면<br />=&gt; 굳이 새 클래스를 정의할 필요는 없다</li></ul></li></ul><h1>20. '값에 의한 전달'보다는 '상수객체 참조자에 의한 전달' 방식을 택하는 편이 대개 낫다</h1><h3>'값에 의한 전달'보다는 '상수 객체 참조자에 의한 전달'을 선호합시다. 대체적으로 효율적일 뿐만 아니라 복사손실 문제까지 막아 줍니다.</h3><ul><li><p>c++은 기본적으로 c에서부터 pass-by-value 방식 사용</p><ul><li><p>이로 인해 매개변수는 인자의 사본을 통해 초기화되며, 함수를 호출한 쪽은 그 함수가 반환한 값의 사본을 돌려받음</p></li><li><p>그리고 이 사본을 만들어내는 곳이 복사 생성자</p><ul><li><p>여기서 고비용이 발생할 수 있음</p></li></ul></li></ul></li><li><p>따라서 다음처럼 상수 객체에 대한 참조자 전달 방식을 추천 </p><table class="wysiwyg-macro" data-macro-name="code" data-macro-id="0c25f338-f036-4fff-a8aa-2816202af562" data-macro-schema-version="1" style="background-image: url(/plugins/servlet/confluence/placeholder/macro-heading?definition=e2NvZGV9&amp;locale=en_GB&amp;version=2); background-repeat: no-repeat;" data-macro-body-type="PLAIN_TEXT"><tr><td class="wysiwyg-macro-body"><pre>bool validateStudent(const Student&amp; s);</pre></td></tr></table><p> </p><ul><li>복사 손실 문제 사라짐</li><li>인자는 const이므로 변화로부터 안전</li></ul></li></ul><h3>단, 기본제공 타입 및 STL 반복자, 그리고 함수 객체 타입은 '값에 의한 전달'이 더 적절</h3>
<p>&nbsp;</p>
<html>
<body>
<!--StartFragment-->

<p>&nbsp;</p>         <h1>11. operator=에서는 자기대입에 대한 처리가 빠지지 않도록 하자</h1><h3>operator=을 구현할 때, 어떤 객체가 그 자신에 대입되는 경우를 제대로 처리하도록 만듭시다.</h3><ul><li><p>원본 객체와 복사대상 객체의 주소를 비교해도 되고, 문장의 순서를 적절히 조정할 수도 있으며, 복사 후 맞바꾸기 기법을 써도 됩니다.</p></li><li>왜 그래야 하는가?<ul><li><p>자기 대입의 문제 </p><table class="wysiwyg-macro" data-macro-name="code" data-macro-id="201ae78b-098e-4121-87fe-0807cd3ee74c" data-macro-schema-version="1" style="background-image: url(/plugins/servlet/confluence/placeholder/macro-heading?definition=e2NvZGV9&amp;locale=en_GB&amp;version=2); background-repeat: no-repeat;" data-macro-body-type="PLAIN_TEXT"><tr><td class="wysiwyg-macro-body"><pre>class Widget { ... };
--
Widget w;
...
w = w;</pre></td></tr></table><ul><li>문제가 있어 보이지만, 위 코드는 컴파일 실패하지 않는다</li><li>그 말은 <strong>누구나 실수할 수 있다</strong>는 의미</li></ul></li></ul></li><li><p>복사 후 맞바꾸기 기법?</p><table class="wysiwyg-macro" data-macro-name="code" data-macro-id="6bc56390-760f-4d44-be8f-da94357eaf84" data-macro-schema-version="1" style="background-image: url(/plugins/servlet/confluence/placeholder/macro-heading?definition=e2NvZGV9&amp;locale=en_GB&amp;version=2); background-repeat: no-repeat;" data-macro-body-type="PLAIN_TEXT"><tr><td class="wysiwyg-macro-body"><pre>class Widget {
...
void swap(Widget &amp;rhs);    // *this의 데이터 및 rhs이 데이터를 맞바꾸기
...
};
 
Widget&amp; Widget::operator=(const Widget&amp; rhs)
{
Widget temp(rhs);        // rhs의 데이터에 대해 사본을 생성
swap(temp);                // *this의 데이터를 그 사본의 것과 맞바꾸기
return *this;
}
 
Widget&amp; Widget::operator=(Widget rhs)    // rhs는 넘어온 원래 객체의 사본(값에 의한 전달)
{
swap(rhs);                            // *this의 데이터를 이 사본의 데이터와 맞바꾸기
return *this;
}
 
</pre></td></tr></table></li></ul><h3>두 개 이상의 객체에 대해 동작하는 함수가 있다면, 이 함수에 넘겨지는 객체들이 사실 같은 객체인 경우에 정확하게 동작하는지 확인해 보세요.</h3><h1>12. 객체의 모든 부분을 빠짐없이 복사하자</h1><h3>객체 복사 함수는 주어진 객체의 모든 데이터 멤버 및 모든 기본 클래스 부분을 빠뜨리지 말고 복사해야 합니다.</h3><ul><li><p>복사 생성자와 복사 대입 연산자는 비슷한 기능을 수행하게 될 텐데, 코드 중복을 피한다고 한쪽에서 다른 쪽을 호출하도록 하는 행위는 절대로 해선 안됨</p><ul><li><span style="color: rgb(32,31,32);">복사 생성자는 '초기화', 복사 대입 연산자는 '대입'의 기능을 수행하기 때문</span></li><li><span style="color: rgb(32,31,32);"><span style="color: rgb(32,31,32);">복사 생성자는 초기화리스트를 활용하기 때문에 한쪽에서 다른 쪽을 호출하는 건 안된다</span></span></li></ul></li><li><p><span style="color: rgb(32,31,32);"><span style="color: rgb(32,31,32);"><span style="color: rgb(32,31,32);">겹치는 부분이 많다면 그 대신, <strong>제 3의 함수로 빼서 호출 하는 방식</strong>으로 구현할 것 </span></span></span></p><table class="wysiwyg-macro" data-macro-name="code" data-macro-id="81e6e72e-4ac9-4e46-98c6-03008f992919" data-macro-schema-version="1" style="background-image: url(/plugins/servlet/confluence/placeholder/macro-heading?definition=e2NvZGV9&amp;locale=en_GB&amp;version=2); background-repeat: no-repeat;" data-macro-body-type="PLAIN_TEXT"><tr><td class="wysiwyg-macro-body"><pre>PriorityCustomer::PriorityCustomer(const PriorityCustomer&amp; rhs)
:priority(rhs.priority), Customer(rhs) // 부모 복사 생성자 호출 ( 초기화 리스트 )
{
logCall("PriorityCustomer copy construcor");
}
 
PriorityCustomer&amp; PriorityCustomer::operator=(const PriorityCustomer&amp; rhs)
{
logCall("PriorityCustomer copy assignment operator");
priority = rhs.priority;
Customer::operator=(rhs); // 부모 복사 대입 연산자 호출
return *this;
}</pre></td></tr></table><p><span style="color: rgb(32,31,32);"> </span></p><p> </p></li></ul><p> </p><h1>13. 자원 관리에는 객체가 그만</h1><h3>자원 누출을 막기 위해, 생성자 안에서 자원을 획득하고 소멸자에서 그것을 해제하는 RAII(Resource Acquisition Is Initialization)객체를 사용합시다.</h3><ul><li><p>RAII?</p><ul><li><p>디자인 패턴</p><ul><li><strong>리소스 획득은 초기화다</strong></li><li><p>획득한 자원은 가능한 빨리 해당 자원을 관리하는 객체에 넘겨줄 것</p></li></ul></li><li>스택에 할당된 메모리는 자동으로 해제된다는 것을 이용한 디자인 패턴</li></ul></li><li>tr1::shared_ptr(c++ 11부터는 std::shared_ptr), auto_ptr(c++11 부터는 deprecated, 대체제 : std::unique_ptr)가 RAII로 구현되어 있다.<ul><li>shared_ptr이 복사 시의 동작이 직관적이기 때문에 대게 낫다</li><li>auto_ptr은 복사되는 원본 객체를 null로 만든다</li><li>단, 이 두 포인터는 소멸자 내부에서 delete[]가 아니라 delete를 사용하므로, 동적으로 할당한 배열에 대해서 사용하지 말 것</li></ul></li></ul><p> </p><h1>14. 자원 관리 클래스의 복사 동작에 대해 진지하게 고찰하자</h1><h3>실제 자원을 직접 접근해야 하는 기존 API들도 많기 때문에, RAII클래스를 만들 때는 그 클래스가 관리하는 자원을 얻을 수 있는 방법을 열어 주어야 합니다.</h3><ul><li><p>auto_ptr과 shared_ptr은 힙에 생성되는 객체를 처리할 수 있는 스마트 포인터</p><ul><li>만약 힙에 생성되지 않는 자원은 어떻게 처리?<ul><li>예) 뮤텍스의 lock. 잠금 해제가 필요</li><li><p>이 때는 RAII를 적용한 클래스를 만들어야 할 것 </p><table class="wysiwyg-macro" data-macro-name="code" data-macro-id="1ba8751a-3bd2-41c1-a7d5-f743eb483fa8" data-macro-schema-version="1" style="background-image: url(/plugins/servlet/confluence/placeholder/macro-heading?definition=e2NvZGV9&amp;locale=en_GB&amp;version=2); background-repeat: no-repeat;" data-macro-body-type="PLAIN_TEXT"><tr><td class="wysiwyg-macro-body"><pre>class Lock{
public:
explicit Lock(Mutex* pm) : mutexPtr(pm)
{
lock(mutexPtr);
}
~Lock()
{
unlock(mutexPtr);
}
 
private:
Mutex *mutexPtr;
}</pre></td></tr></table></li><li>위 RAII 객체가 복사할 때는 어떻게 처리?<ul><li>복사 금지</li><li><p>관리하는 자원에 대한 참조 카운팅 수행 </p><table class="wysiwyg-macro" data-macro-name="code" data-macro-id="87beeb7f-4603-40fc-9bc1-ce1db42363ad" data-macro-schema-version="1" style="background-image: url(/plugins/servlet/confluence/placeholder/macro-heading?definition=e2NvZGV9&amp;locale=en_GB&amp;version=2); background-repeat: no-repeat;" data-macro-body-type="PLAIN_TEXT"><tr><td class="wysiwyg-macro-body"><pre>class Lock{
public:
explicit Lock(Mutex *pm) : mutexPtr(pm, unlock)
{
lock(mutexPtr.get());
}
 
private:
std::shared_ptr&lt;Mutex> mutexPtr;
}</pre></td></tr></table></li><li>관리하고 있는 자원을 deep copy</li><li>관리하고 있는 자원의 소유권을 옮김<ul><li>auto_ptr 처럼<br /><ul><li>c++11 이후면 std:unique_ptr 활용</li></ul></li></ul></li></ul></li></ul></li></ul></li></ul><p> </p><h1>15. 자원 관리 클래스에서 관리되는 자원은 외부에서 접근할 수 있도록 하자</h1><h3>실제 자원을 직접 접근해야 하는 기존 API들도 많기 때문에, RAII클래스를 만들 때는 그 클래스가 관리하는 자원을 얻을 수 있는 방법을 열어 주어야 합니다</h3><ul style="list-style-type: square;"><li><p>RAII 객체에서 직접 실제 자원으로 변환할 방법이 필요</p><ul style="list-style-type: square;"><li>명시적 변환<ul style="list-style-type: square;"><li>get()과 같은 함수로 자원의 포인터를 얻을 수 있도록 한다</li></ul></li><li>암시적 변환<ul style="list-style-type: square;"><li>-&gt;와 *의 연산자 오버로딩으로 자원에 접근하도록 만들거나 암시적 변환 함수를 직접 제공</li></ul></li></ul></li></ul><p> </p><h3>자원 접근은 명시적 변환 혹은 암시적 변환을 통해 가능합니다. 안전성만 따지면 명시적 변환이 대체적으로 더 낫지만, 고객 편의성을 놓고 보면 암시적 변환이 괜찮습니다.</h3><h1>16. new 및 delete를 사용할 때는 형태를 반드시 맞추자</h1><h3>new 표현식에 []를 썼으면, 대응되는 delete 표현식에도 []를 써야 합니다. 마찬가지로 new 표현식에 []를 안 썼으면, 대응되는 delete 표현식에도 []를 쓰지 말아야 합니다</h3><ul><li><p>[ ]를 사용해 배열 요소로 할당했다면, 당연히 삭제도 배열 단위로 삭제해야 한다</p><ul><li>당연한 말 같지만, 누구나 실수할 수 있다</li></ul></li><li>실수의 여지를 줄이려면,<ul><li>배열 타입은 typedef로 만들지 않는 것이 좋다</li><li>string이나 vector 같은 좋은 클래스 템플릿이 있어서 잘 활용하면 동적 할당 배열이 필요해질 경우는 거의 없을 것<ul><li><strong>vector&lt;string&gt;</strong></li></ul></li></ul></li></ul><h1>17. new로 생성한 객체를 스마트 포인터에 저장하는 코드는 별도의 한 문장으로 만들자</h1><h3>new로 생성한 객체를 스마트 포인터로 넣는 코드는 별도의 한 문장으로 만듭시다. 이것이 안 되어 있으면, 예외가 발생될 때 디버깅하기 힘든 자원 누출이 초래될 수 있습니다.</h3><ul><li><p>다음 코드는 컴파일 된다 </p><table class="wysiwyg-macro" data-macro-name="code" data-macro-id="2bd90e00-2fc4-4ad9-b923-eabec6e4efa9" data-macro-schema-version="1" style="background-image: url(/plugins/servlet/confluence/placeholder/macro-heading?definition=e2NvZGV9&amp;locale=en_GB&amp;version=2); background-repeat: no-repeat;" data-macro-body-type="PLAIN_TEXT"><tr><td class="wysiwyg-macro-body"><pre>processWidget(shared_ptr&lt;Widget>(new Widget), getPriority());</pre></td></tr></table></li><li><p>그러나 다음 코드는 컴파일 실패 </p><table class="wysiwyg-macro" data-macro-name="code" data-macro-id="47e7e3b2-ad51-4374-a3f7-4065fca467db" data-macro-schema-version="1" style="background-image: url(/plugins/servlet/confluence/placeholder/macro-heading?definition=e2NvZGV9&amp;locale=en_GB&amp;version=2); background-repeat: no-repeat;" data-macro-body-type="PLAIN_TEXT"><tr><td class="wysiwyg-macro-body"><pre>void processWidget(std::shared_ptr&lt;Widget> pw, int priority);
// 호출
processWidget(new Widget, getPriority());</pre></td></tr></table><p> </p><ul><li>shared_ptr의 생성자는 explicit 키워드가 선언되어 있기 때문</li></ul></li><li>주의할 점<ul><li>컴파일러마다 함수 인자에 대한 연산 순서가 다르다</li><li>new Widget과 shared_ptr에 저장되는 사이에 getPriority()를 호출하던 도중 예외가 발생할 수 있음<ul><li>문제가 발생할 경우 디버깅도 굉장히 힘들다</li></ul></li></ul></li><li><p>따라서 다음 처럼 스마트 포인터에 객체를 저장하는 부분은 별도의 문장으로 만들 것 </p><table class="wysiwyg-macro" data-macro-name="code" data-macro-id="78e334dc-fe85-4d0d-93a8-d61a5a385358" data-macro-schema-version="1" style="background-image: url(/plugins/servlet/confluence/placeholder/macro-heading?definition=e2NvZGV9&amp;locale=en_GB&amp;version=2); background-repeat: no-repeat;" data-macro-body-type="PLAIN_TEXT"><tr><td class="wysiwyg-macro-body"><pre>std::shared_ptr&lt;Widget> pw(new Widget);
processWidget(pw, getPriority());</pre></td></tr></table></li><li><p>추가 예시 참고</p><table class="wysiwyg-macro" data-macro-name="code" data-macro-id="18f09813-01fa-46da-89e5-2ea611818648" data-macro-schema-version="1" style="background-image: url(/plugins/servlet/confluence/placeholder/macro-heading?definition=e2NvZGV9&amp;locale=en_GB&amp;version=2); background-repeat: no-repeat;" data-macro-body-type="PLAIN_TEXT"><tr><td class="wysiwyg-macro-body"><pre>// Function parameter pass by value involves copy initialization, not direct initialization.
class Example {
public:
Example() {}
explicit Example(const Example&amp; ex) {}
Example&amp; operator=(const Example&amp; ex) {}
};
void test(Example ex) {}
int main() {
Example ex;
test(Example());  // compile error! // means "Example test(Example)::ex = Example();"
test(ex);         // compile error! // means "Example test(Example)::ex = main()::ex;"
return 0;
}</pre></td></tr></table><p> </p><ul><li>함수 매개변수로 pass by value를 할 때는 direct-initialization이 아니라 copy-initialization으로 인식됨</li><li>따라서 위와 같이 compile error 발생</li></ul></li></ul><h1>18. 인터페이스 설계는 제대로 쓰기엔 쉽게, 엉터리로 쓰기엔 어렵게 하자</h1><h3>좋은 인터페이스는 제대로 쓰기엔 쉬우며 엉터리로 쓰기엔 어렵습니다. 인터페이스를 만들 때는 이 특성을 지닐 수 있도록 고민하고 또 고민합시다.</h3><ul><li><p>코드 예시 </p><table class="wysiwyg-macro" data-macro-name="code" data-macro-id="cdc2131a-bd39-42be-ad72-3a1319d03c6e" data-macro-schema-version="1" style="background-image: url(/plugins/servlet/confluence/placeholder/macro-heading?definition=e2NvZGV9&amp;locale=en_GB&amp;version=2); background-repeat: no-repeat;" data-macro-body-type="PLAIN_TEXT"><tr><td class="wysiwyg-macro-body"><pre>class BadDate {
public:
BadDate(int month, int day, int year);
};
 
class Month {
public:
static Month Jan;    // Incorrect!
static const Month&amp; Feb() {    // Case 1
static Month m(2);
return m;
}
static Month Mar() { return Month(3); }    // Case 2
private:
explicit Month(int m)
: month(m) {}
int month;
};
 
Month Month::Jan(1);
struct Day {
explicit Day(int d)
: day(d) {}
int day;
};
struct Year {
explicit Year(int y)
: year(y) {}
int year;
};
class Date {
public:
Date(Month month, Day day, Year year);
};
int main() {
BadDate badDate(1996, 2, 2);    // mistake of user!
Date date(Month::Feb(), Day(2), Year(1996));
}</pre></td></tr></table><p> </p><ul><li>BadDate에서 실수의 여지<ul><li><span style="color: rgb(32,31,32);">BadDate처럼 날짜를 int로만 받으면</span><ul><li><span style="color: rgb(32,31,32);">사용자의 실수로 인해 parameter의 순서가 바뀌는 일이 생길 수 있음</span></li><li><span style="color: rgb(32,31,32);">따라서 사용자가 명시적으로 타입을 지정하도록 강제한다면</span><ul><li><strong><span style="color: rgb(32,31,32);">컴파일 타임에 실수를 알 수 있다</span></strong></li></ul></li></ul></li></ul></li><li>Month 클래스 <br /><ul><li>BadDate에서 개선하여, 각각 Month, Day, Year에 해당하는 클래스(혹은 구조체)를 만들고, 생성자를 explicit으로 만들었다<ul><li>사용자가 Year(1996)과 같이 타입과 값을 함께 명시하도록 함으로서 실수를 방지</li></ul></li><li>더 나아가 사용자에게 유효값만을 강제하고 싶을 경우,<ul><li>유효한 Month의 집합을 미리 정의<ul><li>단, static으로 객체들의 집합을 미리 정의해 놓으면 안됨<ul><li>비지역 정적 객체의 초기화 순서를 예측할 수 없기 때문</li></ul></li></ul></li></ul></li><li>Case 1의 경우<ul><li>집합 객체를 읽기만 했을 경우 새로운 객체 생성를 막기 위해서 사용</li><li>이 때 비지역 정적 객체의 초기화 여부를 check하기 위한 코드가 함수 처음에 들어가므로 이에 따른 overload가 있다는 점은 염두에 둘 것</li><li>또한 멀티쓰레드 환경에서 동기화문제가 발생하지 않을 경우에만 사용가능</li></ul></li><li>Case 2가 좀 더 범용적</li></ul></li></ul></li></ul><h3>주의할 점</h3><ul style="list-style-type: square;"><li>교차 DLL 문제 (cross-DLL problem)<ul style="list-style-type: square;"><li>참고 링크 : <a href="https://stackoverflow.com/questions/443147/c-mix-new-delete-between-libs">https://stackoverflow.com/questions/443147/c-mix-new-delete-between-libs</a></li></ul></li></ul><p> </p><h1>19. 클래스 설계는 타입 설계와 똑같이 취급하자</h1><h3>클래스 설계는 타입 설계입니다. 새로운 타입을 정의하기 전에, 이번 항목에 나온 모든 고려사항을 빠짐없이 점검해 보십시오.</h3><ul><li><p>새로 정의한 타입의 객체 생성 및 소멸은 어떻게 이루어져야 하는가?</p><ul><li>이 부분에 따라 클래스의 생성자 및 소멸자의 설계가 변겸됨</li><li><span>메모리 할당 함수(new, delete) 를 직접 작성할 경우에는 이들 함수의 설계에도 영향을 줌</span></li></ul></li><li><p>객체 초기화는 객체 대입과 어떻게 달라야 하는가?</p><ul><li><span> 생성자와 대입 연산자의 동작 및 둘 사이의 차이점을 결정짓는 요소</span></li></ul></li><li><p>새로운 타입으로 만든 객체가 값에 의해 전달되는 경우에 어떤 의미를 줄 것인가?</p><ul><li>어떤 타입에 대해서 값에 의한 전달을 구현하는 쪽은 복사 생성자인데, 해당 부분에 대한 설계를 어떻게 했느냐는 의미</li></ul></li><li><p>새로운 타입이 가질 수 있는 적법한 값에 대한 제약은 무엇으로 잡을 것인가?</p><ul><li><p>특정 클래스의 데이터 멤버는 몇 가지 값 조합에만 유효하거나, 반대로 특정 값에 대해서는 유효하지 않을 수 있다</p></li><li><p>이러한 특징은 클래스의 불변속성(invariant)이라고 함</p><ul><li><p>클래스 차원에서 일관성 있게 지켜주어야 한다</p></li></ul></li><li><p>예시 </p><table class="wysiwyg-macro" data-macro-name="code" data-macro-id="15a4c518-3c52-4324-b7ed-13ce930ef6a0" data-macro-schema-version="1" style="background-image: url(/plugins/servlet/confluence/placeholder/macro-heading?definition=e2NvZGV9&amp;locale=en_GB&amp;version=2); background-repeat: no-repeat;" data-macro-body-type="PLAIN_TEXT"><tr><td class="wysiwyg-macro-body"><pre>class Rational
{
public:
Rational(int n = 0, int d = 1);
~Rational();
 
public:
void setDenominator(int d)
{
d == 0 ? error_msg("zero divide") : denominator = d;
}
 
 
private:
int numerator, denominator;
};</pre></td></tr></table><ul><li>denominator가 0이 되지 못하도록 막았다</li></ul></li></ul></li><li><p>기존의 클래스 상속 계통망(inheritance graph)에 맞출 것인가?</p><ul><li><p>이미 있는 클래스로부터 상속시킨다고 하면, 당연히 해당 부모 클래스에 의해 제약을 받게 됨</p><ul><li><p>특히 멤버 함수의 가상, 비가상 여부는 가장 큰 요인</p></li></ul></li><li><p>반대로 해당 클래스를 부모 클래스로써 다른 클래스에 상속 시킬 목적으로 설계한다면, 어떤 함수를 가상화 할지도 중요한 결정 요인</p></li></ul></li><li><p>어떤 종류의 타입 변환을 허용할 것인가?</p><ul><li><p>암시적(implicitly) 변환을 허용?</p><ul><li><p>operator T2 와 같은 함수를 따로 준비하던가, 비명시 호출 생성자를 T2의 멤버로 만들어야 함</p></li></ul></li><li><p>명시적(explicit) 타입 변환만 허용?</p><ul><li><p>해당 변환을 맡는 별도 이름의 함수를 만들되 타입 변환 연산자 ( 인자 하나로 호출되는 ) 혹은 비명시호출 생성자는 만들지 말아야 함</p></li></ul></li></ul></li><li><p>어떤 연산자와 함수를 두어야 의미가 있을까?</p><ul><li>클래스 멤버 함수의 목적이 여기서 결정</li></ul></li><li><p>표준 함수들 중 어떤 것을 허용하지 말 것인가?</p></li><li><p>새로운 타입의 멤버에 대한 접근권한을 어느 쪽에 줄 것인가?</p><ul><li>어떤 클래스 멤버를 public, protected, private 영역에 둘 것인가를 결정</li><li>또한 프렌드 함수 및 클래스, 중첩 클래스에 대한 결정에도 영향</li></ul></li><li><p>'선언되지 않은 인터페이스'로 무엇을 둘 것인가?</p><ul><li><p>새로 만들 타입이 제공할 보장이 어떤 종류인지</p></li><li><p>보장하겠다고 선택할 수 있는 후보</p><ul><li><p>수행 성능 및 예외 안전성, 자원 사용</p></li></ul></li><li>보장을 결정하면 그에 맞는 제약도 같이 결정된다</li></ul></li><li><p>새로 만드는 타입이 얼마나 일반적인가?</p><ul><li><span>단순히 다른 클래스 하나가 아니라 동일 계열의 타입군 전체를 정의해야 하는 상황이라면,<br /></span>=&gt; 새로운 클래스가 아닌 새로운 클래스 템플릿을 정의해야 한다.</li></ul></li><li><p>정말로 꼭 필요한 타입인가?</p><ul><li>단순히 비멤버 함수를 새롭게 정의하거나, 템플릿을 몇 개 더 정의해서 해결된다면<br />=&gt; 굳이 새 클래스를 정의할 필요는 없다</li></ul></li></ul><h1>20. '값에 의한 전달'보다는 '상수객체 참조자에 의한 전달' 방식을 택하는 편이 대개 낫다</h1><h3>'값에 의한 전달'보다는 '상수 객체 참조자에 의한 전달'을 선호합시다. 대체적으로 효율적일 뿐만 아니라 복사손실 문제까지 막아 줍니다.</h3><ul><li><p>c++은 기본적으로 c에서부터 pass-by-value 방식 사용</p><ul><li><p>이로 인해 매개변수는 인자의 사본을 통해 초기화되며, 함수를 호출한 쪽은 그 함수가 반환한 값의 사본을 돌려받음</p></li><li><p>그리고 이 사본을 만들어내는 곳이 복사 생성자</p><ul><li><p>여기서 고비용이 발생할 수 있음</p></li></ul></li></ul></li><li><p>따라서 다음처럼 상수 객체에 대한 참조자 전달 방식을 추천 </p><table class="wysiwyg-macro" data-macro-name="code" data-macro-id="0c25f338-f036-4fff-a8aa-2816202af562" data-macro-schema-version="1" style="background-image: url(/plugins/servlet/confluence/placeholder/macro-heading?definition=e2NvZGV9&amp;locale=en_GB&amp;version=2); background-repeat: no-repeat;" data-macro-body-type="PLAIN_TEXT"><tr><td class="wysiwyg-macro-body"><pre>bool validateStudent(const Student&amp; s);</pre></td></tr></table><p> </p><ul><li>복사 손실 문제 사라짐</li><li>인자는 const이므로 변화로부터 안전</li></ul></li></ul><h3>단, 기본제공 타입 및 STL 반복자, 그리고 함수 객체 타입은 '값에 의한 전달'이 더 적절</h3>
<p>&nbsp;</p>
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
<p>&nbsp;</p>         <h1>31. 파일 사이의 컴파일 의존성을 최대로 줄이자</h1><h3>컴파일 의존성을 최소화하는 작업의 배경이 되는 가장 기본적인 아이디어는 '정의' 대신에 '선언'에 의존하게 만들자는 것입니다. 이 아이디어에 기반한 두 가지 접근 방법은 핸들 클래스와 인터페이스 클래스입니다.</h3><ul><li>객체 참조자 및 포인터로 충분한 경우에는 객체를 직접 쓰지 말 것<ul><li>어떤 타입에 대한 참조자 및 포인터를 선언할 때는 그 타입의 선언부만 필요</li><li>반면 어떤 타입의 객체를 정의할 때는 그 타입의 정의가 준비되어 있어야 함</li></ul></li><li>가능한 클래스 정의 대신 클래스 선언에 최대한 의존하도록 만들 것<ul><li>어떤 클래스를 사용하는 함수를 선언할 때는 그 클래스의 정의를 가져오지 않아도 된다</li><li>심지어 그 클래스 객체를 값으로 전달하거나 반환하더라도 클래스 정의가 필요 없다</li></ul></li><li>선언부와 정의부에 대해 별도의 헤더 파일을 제공하자<ul><li>&quot;클래스를 둘로 쪼개자&quot;라는 지침을 따르려면 헤더 파일이 짝으로 있어야 한다<ul><li>선언부를 위한 헤더 파일 &amp; 하나는 정의부를 위한 헤더 파일</li><li>위 두 파일은 관리도 짝 단위로 해야 합니다.<ul><li>양쪽이 항상 똑같이 바뀌어야 한다는 거죠.</li><li>따라서 라이브러리 사용자 쪽에서는 전방 선언 대신에 선언부 헤더 파일을 항상 #include해야 할 것이고,</li><li>라이브러리 제작자 쪽에서는 헤더 파일 두 개를 짝지어 제공하는 일을 잊으면 안된다</li></ul></li></ul></li></ul></li></ul><p> </p><h1>32. public 상속 모형은 반드시 &quot;is-a(...는 ...의 일종이다)&quot;를 따르도록 만들자</h1><h3>public 상속의 의미는 &quot;is-a(...는 ...의 일종)&quot;입니다. 기본 클래스에 적용되는 모든 것들이 파생 클래스에 그대로 적용되어야 합니다. 왜냐하면 모든 파생 클래스 객체는 기본 클래스 객체의 일종이기 때문입니다.</h3><ul><li>왜냐하면 모든 파생 클래스 객체는 기본 클래스 객체의 일종이기 때문입니다<ul><li>기본 클래스의 모든 속성이 파생 클래스에 적용된다는 뜻</li></ul></li><li>다음은 말이 안된다. 코드도 마찬가지<ul><li>Bird를 상속한 날 수 없는 펭귄?</li><li>Rectangle을 상속한 Square?</li></ul></li></ul><h1>33. 상속된 이름을 숨기는 일은 피하자</h1><h3>파생 클래스의 이름은 기본 클래스의 이름을 가립니다. public 상속에서는 이런 이름 가림 현상은 바람직하지 않습니다.</h3><ul><li><p>파생 클래스의 유효 범위(scope)가 기본 클래스 스코프 내에 중첩되어 있으므로, 이름이 같을 때 문제가 발생</p><ul><li>이름 가리기는 함수의 매개변수 타입이 다르건, 가상 함수 건 상관없기 때문</li></ul></li></ul><h3>가려진 이름을 다시 볼 수 있게 하는 방법으로, using 선언 혹은 전달 함수를 쓸 수 있습니다.</h3><ul><li><p>using 선언 예시 </p><table class="wysiwyg-macro" data-macro-name="code" data-macro-id="4f6eb5d6-cbfc-4a10-9f7e-db16fdaa7b38" data-macro-schema-version="1" style="background-image: url(/plugins/servlet/confluence/placeholder/macro-heading?definition=e2NvZGV9&amp;locale=en_GB&amp;version=2); background-repeat: no-repeat;" data-macro-body-type="PLAIN_TEXT"><tr><td class="wysiwyg-macro-body"><pre>class Base {
--
private:
int x;
 
public:
virtual void mf1(void) = 0;
virtual void mf1(int);
virtual void mf2(void);
void mf3(void);
void mf3(double);
...
};
 
class Derived: public Base {
public:
using Base::mf1;    // Base에 있는 것들 중 mf1과 mf3을 이름으로 가린 것들을 Derived의 유효범위에서 볼 수 있도록 만든다 (+ public 멤버로 만든다)
using Base::mf3;
virtual void mf1(void);
void mf3(void);
void mf4(void);
...
};</pre></td></tr></table></li><li><p>전달 함수 예시 </p><table class="wysiwyg-macro" data-macro-name="code" data-macro-id="03f57c2a-f869-4df6-8f94-8fbe26b6329d" data-macro-schema-version="1" style="background-image: url(/plugins/servlet/confluence/placeholder/macro-heading?definition=e2NvZGV9&amp;locale=en_GB&amp;version=2); background-repeat: no-repeat;" data-macro-body-type="PLAIN_TEXT"><tr><td class="wysiwyg-macro-body"><pre>class Base {
public:
virtual void mf1(void) = 0;
virtual void mf1(int);
...
};
 
class Derived: public Base {
public:
virtual void mf1(void) {    // 전달 함수, 암시적으로..인라인 함수
Base::mf1();
}
};
 
...
Derived d;
int x;
 
d.mf1();	// Derived::mf1(매개변수 없는 버전)을 호출. 문제 없음
d.mf1(x);	// 에러 발생! Base::mf1()은 가려져 있음
// 매개변수가 있는 mf1()에 대해서도 전달 함수를 만들면 에러 발생하지 않도록 할 수 있음</pre></td></tr></table></li></ul><h1>34. 인터페이스 상속과 구현 상속의 차이를 제대로 파악하고 구별하자</h1><h3>인터페이스 상속은 구현 상속과 다릅니다. public 상속에서, 파생 클래스는 항상 기본 클래스의 인터페이스를 모두 물려받습니다.</h3><ul style="list-style-type: square;"><li><p>코드 예시 </p><table class="wysiwyg-macro" data-macro-name="code" data-macro-id="f14de336-3bcf-46b9-b700-61e318c88bf7" data-macro-schema-version="1" style="background-image: url(/plugins/servlet/confluence/placeholder/macro-heading?definition=e2NvZGV9&amp;locale=en_GB&amp;version=2); background-repeat: no-repeat;" data-macro-body-type="PLAIN_TEXT"><tr><td class="wysiwyg-macro-body"><pre>//방법1
// 가상 함수의 인터페이스와 그 가상 함수의 기본 구현을 잇는 연결 관계를 끊어 버리는 것
class Airplane {
public:
virtual void fly(const Airport&amp; destination) = 0;
...
protected:
void defaultFly(const Airport&amp; destination);
};
 
void Airplane::defaultFly(const Airport&amp; destination) {
주어진 목적지로 비행기를 날려 보내는 기본 동작 원리를 가진 코드
}
 
class ModelA: public Airplane {
public:
virtual void fly(const Airport&amp; destination) {
defaultFly(destination);
}
...
};
 
class ModelB: public Airplane {
public:
virtual void fly(const Airport&amp; destination) {
defaultFly(destination);
}
...
};
 
// 이제 ModelA, ModelB와 전혀 다른 방식으로 비행하는 ModelC가 자신과 맞지 않는 기본 구현을 우연찮게 물려받을 가능성은 없어짐
// fly가 순수 가상 함수로 선언되어 있어서, ModelC 자신만의 버전을 재정의 하지 않고 ModelC 클래스의 인스턴스를 생성하려 들면 컴파일러가 오류를 뱉어낼 것
 
class ModelC: public Airplane {
public:
virtual void fly(const Airport&amp; destination);
...
};
 
void Modelc::fly(const Airport&amp; destination) {
주어진 목적지로 ModelC 비행기를 날려 보내는 코드
}
 
 
// 방법 2
// defaultFly함수의 구현을 순수 가상 함수 fly의 구현으로 옮기는 방법이 있습니다.
class Airplane {
public:
virtual void fly(const Airport&amp; destination) = 0;
...
};
 
// 순수 가상 함수의 구현
void Airplane::fly(const Airport&amp; destination) {
주어진 목적지로 비행기를 날려 보내는 기본 코드
}
 
class ModelA: public Airplane {
public:
virtual void fly(const Airport&amp; destination) {
Airplane::fly(destination);
}
...
};
 
class ModelB: public Airplane {
public:
virtual void fly(const Airport&amp; destination) {
Airplane::fly(destination);
}
...
};
 
class ModelC: public Airplane {
public:
virtual void fly(const Airport&amp; destination);
...
};
 
void ModelC::fly(const Airport&amp; destination) {
주어진 목적지로 ModelC 비행기를 날려 보내는 코드
}
</pre></td></tr></table><p> </p><ul style="list-style-type: square;"><li><p>방법 2는 첫 번째 해결 방법과 거의 동일하지만, fly와 defaultFly가 하나로 합쳐지는 바람에 함수 양쪽에 각기 다른 보호 수준을 부여할 수 있는 융통성이 날아감</p><ul style="list-style-type: square;"><li><p>즉 defaultFly에 들어 있음으로써, protected 영역에 있었던 코드가 이젠 public 영역에 있게 됨</p></li></ul></li></ul></li></ul><h3>순수 가상 함수는 인터페이스 상속만을 허용합니다.</h3><ul><li><p>파생 클래스에 함수의 인터페이스만을 물려주게 된다. 파생클래스는 반드시 이 함수의 구현부를 제공해야 함</p></li></ul><h3>단순(비순수) 가상 함수는 인터페이스 상속과 더불어 기본 구현의 상속도 가능하도록 지정합니다.</h3><ul><li><p>인터페이스 뿐만 아니라 기본 구현을 물려받게 한다.</p><ul><li><p>단, 파생 클래스에서 사용자가 구현을 제공하지 않았을 경우 기본 구현을 강제로 물려받게 되므로 부작용이 발생할 수 있음</p></li><li><p>그럴 때 다음과 같이 해결 </p><table class="wysiwyg-macro" data-macro-name="code" data-macro-id="6cd515c2-ada6-4e70-8523-7c3e84811ba6" data-macro-schema-version="1" style="background-image: url(/plugins/servlet/confluence/placeholder/macro-heading?definition=e2NvZGV9&amp;locale=en_GB&amp;version=2); background-repeat: no-repeat;" data-macro-body-type="PLAIN_TEXT"><tr><td class="wysiwyg-macro-body"><pre>class foo{
public:
virtual void bar() = 0;
protected:
void defaultBar();
}</pre></td></tr></table></li></ul></li></ul><h3>비가상 함수는 인터페이스 상속과 더불어 필수 구현의 상속도 가하도록 지정합니다.</h3><ul><li><p>파생 클래스가 인터페이스와 더불어 필수적인 구현을 물려받게 한다</p></li><li><p>파생 클래스는 동작을 절대 재정의할 수 없음</p></li></ul><h1>35. 가상 함수 대신 쓸 것들도 생각해 두는 자세를 시시때때로 길러 두자</h1><h3>가상 함수 대신에 쓸 수 있는 다른 방법으로 NVI 관용구 및 전략 패턴을 들 수 있습니다. 이 중 NVI 관용구는 그 자체가 템플릿 메서드 패턴의 한 예입니다.</h3><ul><li><p>NVI 관용구(Non-Virtual Interface = 템플릿 메서드 패턴이라는 고전 디자인 패턴이지만, 이름의 템플릿과 c++의 템플릿은 무관. 그냥 NVI라고 기억할 것)</p><ul><li><p>public 비가상 함수를 구현해 호출부를 열어두고, 해당 함수에서 호출할 private 가상 함수를 만들어 파생 클래스가 이를 재정의</p><ul><li><p>...상속받은 private 가상 함수를 파생 클래스가 재정의할 수 있다! </p><table class="wysiwyg-macro" data-macro-name="code" data-macro-id="2ca0e0c7-3eb5-4846-b78e-37d8d1c66a2e" data-macro-schema-version="1" style="background-image: url(/plugins/servlet/confluence/placeholder/macro-heading?definition=e2NvZGV9&amp;locale=en_GB&amp;version=2); background-repeat: no-repeat;" data-macro-body-type="PLAIN_TEXT"><tr><td class="wysiwyg-macro-body"><pre>class GameCharacter {
public:
int healthValue(void) const { // 파생 클래스는 이제 이 함수를 재정의할 수 없음 (항목 36 참고)
... // 사전 동작 수행
int retVal = doHealthValue(); // 실제 동작 수행
... // 사후 동작 수행
return retVal;
}
...
private:
virtual int doHealthValue(void) const { // 파생 클래스는 이 함수를 재정의할 수 있음
... // 캐릭터 체력치 계산
}
};
 
// 가상 함수가 엄격하게 private일 필요는 없으나, protected나 public으로 선언된다면 NVI 관용구를 쓰는 의미가 없어짐</pre></td></tr></table></li></ul></li></ul></li><li><p>가상 함수를 함수 데이터 포인터 대체</p><ul><li><p>클래스가 함수 포인터를 가지며 이 함수 포인터 멤버에 원하는 비 멤버 함수를 설정할 수 있다. </p><table class="wysiwyg-macro" data-macro-name="code" data-macro-id="25a1c868-3278-49d1-a9b2-772ba6253dfb" data-macro-schema-version="1" style="background-image: url(/plugins/servlet/confluence/placeholder/macro-heading?definition=e2NvZGV9&amp;locale=en_GB&amp;version=2); background-repeat: no-repeat;" data-macro-body-type="PLAIN_TEXT"><tr><td class="wysiwyg-macro-body"><pre>// 캐릭터의 체력치 계산이 굳이 어떤 캐릭터의 일부일 필요는 없다!
class GameCharacter;         // 전방 선언
 
// 체력치 계산에 대한 기본 알고리즘을 구현한 함수
int defaultHealthCalc(const GameCharacter&amp; gc);
 
class GameCharacter {
public:
typedef int(*HealthCalcFunc)(const GameCharacter&amp;);
 
explicit GameCharacter(HealthCalcFunc hcf = defaultHealthCalc) : healthFunc(hcf) {}
 
int healthValue(void) const {
return healthFunc(*this);
}
...
private:
HealthCalcFunc healthFunc;
};
 
// GameCharacter 클래스 계통에 가상 함수를 심는 방법과 비교하면, 좀 더 융통성을 갖고 있음
 
// 1. 같은 캐릭터 타입으로부터 만들어진 객체(인스턴스)들도 체력치 계산 함수를 각각 다르게 가질 수 있음
class EvilBadGuy: public GameCharacter {
public:
explicit EvilBadGuy(HealthCalcFunc hcf = defaultHealthCalc)
: GameCharacter(hcf) {
...
}
...
};
 
// 다른 동작 원리로 구현된 체력치 계산 함수들
int loseHealthQuickly(const GameCharacter&amp;);
int loseHealthSlowly(const GameCharacter&amp;);
 
// 같은 타입인데도 체력치 변화가 다르게 나오는 캐릭터들
EvilBadGuy ebg1(loseHealthQuickly);
EvilBadGuy ebg2(loseHealthSlowly);
 
// 2. 게임이 실행되는 도중에 특정 캐릭터에 대한 체력치 계산 함수를 바꿀 수 있다
// 예를 들어 GameCharacter 클래스에서 setHealthCalculator라는 멤버 함수를 제공하고 있다면 이를 통해 현재 쓰이는 체력치 계산 함수의 교체가 가능해지는 것
 
</pre></td></tr></table></li></ul></li><li><p>가상 함수를 tr1::function(std::function)데이터 멤버로 대체</p><ul><li><p>함수 포인터를 std::function으로 대체해 다양한 융통성을 얻어낼 수 있다 </p><table class="wysiwyg-macro" data-macro-name="code" data-macro-id="c6f0add6-785c-40f8-985c-b588ed1a3de8" data-macro-schema-version="1" style="background-image: url(/plugins/servlet/confluence/placeholder/macro-heading?definition=e2NvZGV9&amp;locale=en_GB&amp;version=2); background-repeat: no-repeat;" data-macro-body-type="PLAIN_TEXT"><tr><td class="wysiwyg-macro-body"><pre>class GameCharacter;							// 전과 동일
int defaultHealthCalc(const GameCharacter&amp; gc);	// 전과 동일
 
class GameCharacter {
public:
// HealthCalcFunc는 함수호출성 객체로써, GameCharacter와 호환되는 어떤 것이든 넘겨받아서 호출될 수 있으며 int와 호환되는 모든 타입의 객체를 반환
typedef std::tr1::function&lt;int (const GameCharacter&amp;)> HealthCalcFunc;
explicit GameCharacter(HealthCalcFunc hcf = defaultHealthCalc) : healthFunc(hcf) {}
 
int healthValue(void) const {
return healthFunc(*this);
}
...
private:
HealthCalcFunc healthFunc;
};
 
// 함수 포인터를 사용한 것과 크게 다를 것은 없다
// 다른 점이 있다면 좀더 "일반화된" 함수포인터를 사용했다는 것
 
// 덕분에 사용자 쪽에선 체력치 계산 함수의 융통성이 매우 커짐
 
// 반환 타입이 int와 호환되기만 하면 됨
short calcHealth(const GameCharacter&amp;);
 
// 체력치 계산용 함수 객체를 만들기 위한 클래스
struct HealthCalculator {
int operator()(const GameCharacter&amp;) const {
...
}
};
 
class GameLevel {
public:
// 반환 타입이 int와 호환되기만 하면 된다
float health(const GameCharacter&amp;) const;
...
};
 
// 바로 이전의 예제 코드에 나온 것과 동일
class EvilBadGuy: public GameCharacter {
...
};
 
// 또 하나의 캐릭터 타입.
// 생성자는 EvilBadGuy와 똑같다고 가정
class EyeCandyCharacter: public GameCharacter {
...
};
 
// 체력치 계산을 위한 함수를 사용하는 캐릭터
EvilBadGuy ebg1(calcHealth);
 
// 체력치 계산을 위한 함수를 사용하는 캐릭터
EyeCandyCharacter eccl(HealthCalculator());
 
GameLevel currentLevel;
...
// 체력치 계산을 위한 멤버 함수를 사용하는 캐릭터
EvilBadGuy ebg2(
std::tr1::bind(&amp;GameLevel::health, currentLevel, _1)
);
 
</pre></td></tr></table></li></ul></li><li><p>고전적 전략 패턴</p><ul><li><p>한쪽 클래스의 가상 함수를 다른 계층의 가상 함수로 대체하는 전통적 패턴 </p><table class="wysiwyg-macro" data-macro-name="code" data-macro-id="8dc19628-4466-43e5-87b7-a1158ac4b8a7" data-macro-schema-version="1" style="background-image: url(/plugins/servlet/confluence/placeholder/macro-heading?definition=e2NvZGV9&amp;locale=en_GB&amp;version=2); background-repeat: no-repeat;" data-macro-body-type="PLAIN_TEXT"><tr><td class="wysiwyg-macro-body"><pre>// ※ "고전적인" 전략 패턴?
// 체력치 계산 함수를 나타내는 클래스 계통을 아예 따로 만들고, 실제 체력치 계산 함수는 이 클래스 계통의 가상 멤버 함수로 만드는 것
 
class GameCharacter;    // 전방 선언
class HealthCalcFunc {
public:
...
virtual int calc(const GameCharacter&amp; gc) const {
...
}
...
};
 
HealthCalcFunc defaultHealthCalc;
 
class GameCharacter {
public:
explicit GameCharacter(HealthCalcFunc *phcf = &amp;defaultHealthCalc)
: pHealthCalc(phcf)
{}
 
int healthValue(void) const {
return pHealthCalc->calc(*this);
}
...
private:
HealthCalcFunc *pHealthCalc;
};
 
</pre></td></tr></table></li></ul></li><li>위 패턴들이 있다는 것을 기억해두고, 가상 함수 쓸 때 한 번 씩 다시 들여다 보자...</li></ul><h1>36. 상속받은 비가상 함수를 파생 클래스에서 재정의하는 것은 절대 금물!</h1><h3>비가상 함수는 정적 바인딩되고, 가상 함수는 동적 바인딩 된다.</h3><ul><li><p>예시 </p><table class="wysiwyg-macro" data-macro-name="code" data-macro-id="84a62e6c-c44b-4270-a04a-d3aa2fa40145" data-macro-schema-version="1" style="background-image: url(/plugins/servlet/confluence/placeholder/macro-heading?definition=e2NvZGV9&amp;locale=en_GB&amp;version=2); background-repeat: no-repeat;" data-macro-body-type="PLAIN_TEXT"><tr><td class="wysiwyg-macro-body"><pre>class B {
public:
void mf();
...
};
 
class D: public B {
public:
void mf();	// B::mf를 가려버린다
...
};
 
pB->mf();	// B::mf를 호출
pD->mf();	// D::mf를 호출</pre></td></tr></table></li></ul><ul style="list-style-type: square;"><li style="list-style-type: none;background-image: none;"><ul style="list-style-type: square;"><li>재정의한다면 &quot;클래스D는 클래스B의 일종이다&quot;라는 상속의 명제가 틀려버리게 됨<ul style="list-style-type: square;"><li>따라서 비가상 함수를 파생 클래스에서 재정의하지 말 것</li><li>선택할 것<br /><ul style="list-style-type: square;"><li>재정의 하지 않고 B::mf를 호출 시키던지</li><li>mf()를 가상함수로 만들던지</li></ul></li></ul></li><li>항목 7 + 항목 5도 다시 기억해볼 것<ul style="list-style-type: square;"><li><strong>항목 7 : 다형성을 부여한 기본 클래스의 소멸자는 반드시 가상 함수로 만들어 두어야 한다</strong></li><li><strong>항목 5 : 소멸자는 사용자가 선언하지 않으면 컴파일러가 자동으로 만들어 준다<br /></strong><strong>=&gt; 항목 36의 문제 발생</strong></li></ul></li></ul></li></ul><p> </p><h1>37. 어떤 함수에 대해서도 상속받은 기본 매개변수 값은 절대로 재정의하지 말자</h1><h3>상속받은 기본 매개변수(디폴트 매개변수) 값은 절대로 재정의해서는 안 됩니다. 왜냐하면 기본 매개변수 값은 정적으로 바인딩되는 반면, 가상 함수(여러분이 오버라이드할 수 있는 유일한 함수이죠)는 동적으로 바인딩되기 때문입니다.</h3><ul><li><p>문제가 되는 코드 </p><table class="wysiwyg-macro" data-macro-name="code" data-macro-id="3cdf9d68-d214-4730-afce-fa59173c0a38" data-macro-schema-version="1" style="background-image: url(/plugins/servlet/confluence/placeholder/macro-heading?definition=e2NvZGV9&amp;locale=en_GB&amp;version=2); background-repeat: no-repeat;" data-macro-body-type="PLAIN_TEXT"><tr><td class="wysiwyg-macro-body"><pre>class Shape {
public:
enum ShapeColor { Red, Green, Blue };
 
virtual void draw(ShapeColor color = Red) const = 0;
...
};
 
class Rectangle: public Shape {
public:
virtual void draw(ShapeColor color = Red) const;
...
};
 
// Shape 클래스에서 기본 매개변수 값이
// 변하기라도 해 보세요. 이 값을
// 반복하고 있는 파생 클래스는
// 모두 그 값을 바꿔야 할 것입니다.
 
</pre></td></tr></table><p> </p><ul><li>문제점<ul><li><strong>코드 중복</strong> 뿐 아니라</li><li><strong>의존성</strong>까지 걸려있음<br /><ul><li>Shape클래스에서 ShapeColor color = Red가 Green으로 바뀐다면?</li><li>파생 클래스도 똑같이 해줘야 함</li></ul></li></ul></li></ul></li><li><p>비가상 인터페이스 관용구(<strong>NVI 관용구</strong>)로 해결하는 코드 </p><table class="wysiwyg-macro" data-macro-name="code" data-macro-id="6c7515ce-e526-4f22-b8b0-3927fbfceda3" data-macro-schema-version="1" style="background-image: url(/plugins/servlet/confluence/placeholder/macro-heading?definition=e2NvZGV9&amp;locale=en_GB&amp;version=2); background-repeat: no-repeat;" data-macro-body-type="PLAIN_TEXT"><tr><td class="wysiwyg-macro-body"><pre>class Shape {
public:
enum ShapeColor { Red, Green, Blue };
void draw(ShapeColor color = Red) const {	// 이제는 비가상 함수
doDraw(color);							// 가상 함수를 호출
}
...
 
private:
virtual void doDraw(ShapeColor color) const = 0;	// 진짜 작업은 이 함수에서
};
 
class Rectangle: public Shape {
public:
...
private:
virtual void doDraw(ShapeColor color) const;	// 기본 매개변수 값이 없다!
...
};
 
</pre></td></tr></table></li></ul><h1>38. &quot;has-a(...는 ...를 가짐)&quot; 혹은 &quot;is-implemented-in-terms-of(...는 ...를 써서 구현됨)&quot;를 모형화할 때는 객체 합성을 사용하자</h1><h3>객체 합성(composition)의 의미는 public 상속이 가진 의미와 완전히 다릅니다.</h3><ul><li><p>public 상속</p><ul><li>is-a (...는 ...의 일종)</li></ul></li><li>반면 객체 합성은 하단 참조</li></ul><h3>응용 영역에서 객체 합성의 의미는 has-a(...는 ...를 가짐)입니다. 구현 영역에서는 is-implemented-in-terms-of(...는 ...를 써서 구현됨)의 의미를 갖습니다.</h3><ul><li><p>has-a 예시 </p><table class="wysiwyg-macro" data-macro-name="code" data-macro-id="d34144a6-0a7e-4702-af7d-b0b627829e3b" data-macro-schema-version="1" style="background-image: url(/plugins/servlet/confluence/placeholder/macro-heading?definition=e2NvZGV9&amp;locale=en_GB&amp;version=2); background-repeat: no-repeat;" data-macro-body-type="PLAIN_TEXT"><tr><td class="wysiwyg-macro-body"><pre>class Address { ... };
class PhoneNumber { ... };
class Person {
public:
...
private:
std::string name;
Address address;
PhoneNumber voiceNumber;
PhoneNumber faxNumber;
};</pre></td></tr></table></li><li><p>is-implremented-in-terms-of 예시 </p><table class="wysiwyg-macro" data-macro-name="code" data-macro-id="33ca2c9c-a390-4eb6-befd-2e5e0992442c" data-macro-schema-version="1" style="background-image: url(/plugins/servlet/confluence/placeholder/macro-heading?definition=e2NvZGV9&amp;locale=en_GB&amp;version=2); background-repeat: no-repeat;" data-macro-body-type="PLAIN_TEXT"><tr><td class="wysiwyg-macro-body"><pre>template&lt;typename T>
bool Set&lt;T>::member(const T&amp; item) const {
return std::find(rep.begin(), rep.end(), item) != rep.end();
}
 
template&lt;typename T>
void Set&lt;T>::insert(const T&amp; item) {
if (!member(item)) rep.push_back(item);
}
 
template&lt;typename T>
void Set&lt;T>::remove(const T&amp; item) {
typename std::list&lt;T>::iterator it = std::find(rep.begin(), rep.end(), item); // typename은 항목 42 참조
 
if (it != rep.end()) rep.erase(it);
}
 
template&lt;typename T>
std::size_t Set&lt;T>::size() const {
return rep.size();
} </pre></td></tr></table><p> </p><ul><li>is-a와 구분해서 생각할 것<ul><li><strong>public 상속을 써야할 때 vs 객체 합성을 써야할 때</strong><ul><li>그럼 private 상속은? 항목 39 참조</li></ul></li></ul></li></ul></li></ul><h1>39. private 상속은 심사숙고해서 구사하자</h1><h3>private 상속의 의미는 is-implemented-in-terms-of(...는 ...를 써서 구현됨)입니다. 대개 객체 합성과 비교해서 쓰이는 분야가 많지는 않지만, 파생 클래스 쪽에서 기본 클래스의 protected 멤버에 접근해야 할 경우 혹은 상속받은 가상 함수를 재정의해야 할 경우에는 private 상속이 나름대로 의미가 있습니다.</h3><ul><li><p><span style="color: rgb(32,31,32);"><span style="color: rgb(32,31,32);">가급적이면  private 상속보다는 객체 합성을 쓰되, 꼭 필요한 경우에만 prviate 상속을 써야 한다</span></span></p></li><li><p><span style="color: rgb(32,31,32);">private 상속을 쓴 경우 </span></p><table class="wysiwyg-macro" data-macro-name="code" data-macro-id="dc838506-be57-4e45-8a61-565f0139ea3b" data-macro-schema-version="1" style="background-image: url(/plugins/servlet/confluence/placeholder/macro-heading?definition=e2NvZGV9&amp;locale=en_GB&amp;version=2); background-repeat: no-repeat;" data-macro-body-type="PLAIN_TEXT"><tr><td class="wysiwyg-macro-body"><pre>class Timer {
public:
explicit Timer(int tickFrequency);
 
virtual void onTick(void) const;    // 일정 시간이 경과할 때마다 자동으로 호출
...
};
 
class Widget: private Timer {
private:
virtual void onTick(void) const;    // Widget 사용 자료 등을 수집
...
};</pre></td></tr></table><p> </p><ul><li>그러나 다음처럼 private를 사용하지 않을 수도 있다</li></ul></li><li><p><span style="color: rgb(32,31,32);">private 상속을 피하는 방법</span></p><table class="wysiwyg-macro" data-macro-name="code" data-macro-id="da741dd1-04cf-4749-8f4c-3305c677bbcb" data-macro-schema-version="1" style="background-image: url(/plugins/servlet/confluence/placeholder/macro-heading?definition=e2NvZGV9&amp;locale=en_GB&amp;version=2); background-repeat: no-repeat;" data-macro-body-type="PLAIN_TEXT"><tr><td class="wysiwyg-macro-body"><pre>class Timer {
public:
explicit Timer(int tickFrequency);
 
virtual void onTick(void) const;    // 일정 시간이 경과할 때마다 자동으로 호출
...
};
 
class Widget {
private:
class WidgetTimer: public Timer {
public:
virtual void onTick(void) const;
...
};
 
WidgetTimer timer;
};</pre></td></tr></table><p> </p><ul><li>private 상속을 피한 이유<ul><li>Widget 클래스를 설계하는 데 있어서 파생은 가능하게 하되, 파생 클래스에서 onTick을 재정의할 수 없도록 설계 차원에서 막을 수 있음</li><li>Widget의 컴파일 의존성을 최소화<ul><li>Widget이 Timer에서 파생된 상태라면, Widget이 컴파일될 때 Timer의 정의도 끌어올 수 있어야 하기 때문에, Timer.h 같은 헤더를 #include 해야 할지도 모름</li><li>위 코드처럼 WidgetTimer의 정의를 Widget으로부터 빼내고 Widget이 WidgetTimer 객체에 대한 포인터만 갖도록 만들어 두면, WidgetTimer 클래스를 간단히 선언하는 것으로 컴파일 의존성 회피</li></ul></li></ul></li></ul></li></ul><div><span style="color: rgb(32,31,32);"><span style="color: rgb(32,31,32);"> </span></span><h3>객체 합성과 달리, private 상속은 공백 기본 클래스 최적화(EBO)를 활성화시킬 수 있습니다.이 점은 객체 크기를 가지고 고민하는 라이브러리 개발자에게 꽤 매력적인 특징이 되기도 합니다.</h3><span style="color: rgb(32,31,32);"><span style="color: rgb(32,31,32);"> </span></span><ul><li>공백 클래스(empty class)?<ul><li>비정적 데이터 멤버, 가상 멤버 함수, 가상 기본 클래스를 모두 갖고 있지 않은 클래스</li><li><p>대부분의 경우 크기는 sizeof(char)</p><ul><li><p>공백 클래스는 개념적으로는 메모리 공간을 차지하지 않아야 하지만, C++에는 &quot;독립 구조의 객체는 반드시 크기가 0을 넘어야 하므로...</p></li></ul></li></ul></li><li><p>가급적이면  private 상속보다는 객체 합성을 쓰되, 꼭 필요한 경우에만 prviate 상속을 써야 한다 </p><table class="wysiwyg-macro" data-macro-name="code" data-macro-id="220a9459-aaa1-4fc6-b6a2-a5a587e6e14b" data-macro-schema-version="1" style="background-image: url(/plugins/servlet/confluence/placeholder/macro-heading?definition=e2NvZGV9&amp;locale=en_GB&amp;version=2); background-repeat: no-repeat;" data-macro-body-type="PLAIN_TEXT"><tr><td class="wysiwyg-macro-body"><pre>// sizeof(HoldsAnInt) > sizeof(int)와 같은 상황이 발생
class Empty {};
class HoldsAnInt {
private:
int x;
Empty e; // 특히 공백 클래스가 멤버로 선언된 경우 바이트 정렬에 의해 sizeof(char) 보다 큰 공간을 차지하게 될 수도 있음
};
 
// 위 상황을 private 상속으로 해결 가능
 
class HoldsAnInt: private Empty { // Empty 클래스가 전혀 메모리를 차지하지 않게 됨
private:
int x;
};
 
// 즉, sizeof(HoldsAnInt) == sizeof(int) 가 성립
// 이를 "공백 기본 클래스 최적화 (empty base optimization: EBO)"라고 함</pre></td></tr></table><p> </p><ul><li><p>단, 이러한 최적화는 단일 상속에서만 적용되고, 다중 상속에서는 적용되지 않는다</p></li></ul></li></ul></div><h1>40. 다중 상속은 심사숙고해서 사용하자</h1><h3>다중 상속은 단일 상속보다 확실히 복잡합니다. 새로운 모호성 문제를 일으킬 뿐만 아니라 가상 상속이 필요해질 수도 있습니다.</h3><ul><li><p>둘 이상의 기본 클래스에서 같은 이름을 상속 받으면, 모호성이 생겨 버린다</p></li><li>같은 클래스로부터 상속된 두 클래스를 다중 상속하게 되면, 데이터 멤버가 중복 생성된다<ul><li><p>가상상속으로 해결 </p><table class="wysiwyg-macro" data-macro-name="code" data-macro-id="c53663e9-6e57-471d-9047-528d9e497ceb" data-macro-schema-version="1" style="background-image: url(/plugins/servlet/confluence/placeholder/macro-heading?definition=e2NvZGV9&amp;locale=en_GB&amp;version=2); background-repeat: no-repeat;" data-macro-body-type="PLAIN_TEXT"><tr><td class="wysiwyg-macro-body"><pre>class File { ... };
class InputFile : virtual public File { ... };
class OutputFile : virtual public File { ... };
class IOFile : public InputFile, public OutputFile { ... };</pre></td></tr></table></li></ul></li></ul><h3>가상 상속을 쓰면 크기 비용, 속도 비용이 늘어나며, 초기화 및 대입 연산의 복잡도가 커집니다. 따라서 가상 기본 클래스에는 데이터를 두지 않는 것이 현실적으로 가장 실용적입니다.</h3><ul><li><p>가상 기본 클래스는 최대한 사용하지 말 것</p></li><li>기존의 클래스 계통에 파생 클래스를 새로 추가할 때, 그 파생 클래스가 가상 기본 클래스의 초기화를 하도록 구현할 것</li></ul><h3>다중 상속을 적법하게 쓸 수 있는 경우가 있습니다. 여러 시나리오 중 하나는, 인터페이스 클래스로부터 public 상속을 시킴과 동시에 구현을 돕는 클래스로부터 private 상속을 시키는 것입니다.</h3><p> </p>

<p>&nbsp;</p>         <h1>41. 템플릿 프로그래밍의 천릿길도 암시적 인터페이스와 컴파일 타임 다형성부터</h1><h3>클래스 및 템플릿은 모두 인터페이스와 다형성을 지원합니다.</h3><ul><li>명시적 인터페이스<ul><li>소스 코드에 명시적으로 드러나는 인터페이스</li></ul></li><li>런타임 다형성<ul><li>실제 호출이 동적 타입 기반으로 런타임에 결정되는 경우</li></ul></li><li>암시적 인터페이스<ul><li>컴파일 성공을 위해 필요한 유효 표현식</li></ul></li><li>컴파일 타임 다형성<ul><li>컴파일 도중 인스턴스화가 진행되는 함수 템플릿에 어떤 템플릿 매개 변수가 들어가느냐에 따라 호출되는 함수가 달라지는 경우</li></ul></li></ul><h3>클래스의 경우, 인터페이스는 명시적이며 함수의 시그너처를 중심으로 구성되어 있습니다. 다형성은 프로그램 실행 중에 가상 함수를 통해 나타납니다.</h3><ul><li><p>예시 </p><table class="wysiwyg-macro" data-macro-name="code" data-macro-id="405997b2-638c-4c68-836c-b54bccf3fb92" data-macro-schema-version="1" style="background-image: url(/plugins/servlet/confluence/placeholder/macro-heading?definition=e2NvZGV9&amp;locale=en_GB&amp;version=2); background-repeat: no-repeat;" data-macro-body-type="PLAIN_TEXT"><tr><td class="wysiwyg-macro-body"><pre>class Widget {
--
public:
Widget(void);
virtual ~Widget(void);
virtual std::size_t size(void) const;
virtual void normalize(void);
void swap(Widget&amp; other);
...
};
 
void doProcessing(Widget&amp; w) {
if (w.size() > 10 &amp;&amp; w != someNastyWidget) {
Widget temp(w);
temp.normalize();
temp.swap(w);
}
}
 
</pre></td></tr></table><p> </p><ul><li>w는 Widget 타입으로 선언되었기 때문에, w는 Widget 인터페이스를 지원해야 한다<br /><ul><li>명시적 인터페이스</li></ul></li><li>Widget의 멤버 함수 중 몇 개는 가상 함수이므로, 이 가상 함수에 대한 호출은 런타임 다형성에 의해 이루어짐<ul><li>런타임 다형성</li></ul></li></ul></li></ul><h3>템플릿 매개변수의 경우, 인터페이스는 암시적이며 유효 표현식에 기반을 두어 구성됩니다. 다형성은 컴파일 중에 템플릿 인스턴스화와 함수 오버로딩 모호성 해결을 통해 나타납니다.</h3><ul><li><p>예시 </p><table class="wysiwyg-macro" data-macro-name="code" data-macro-id="888cd254-6e70-4808-bf85-b0122cec20ca" data-macro-schema-version="1" style="background-image: url(/plugins/servlet/confluence/placeholder/macro-heading?definition=e2NvZGV9&amp;locale=en_GB&amp;version=2); background-repeat: no-repeat;" data-macro-body-type="PLAIN_TEXT"><tr><td class="wysiwyg-macro-body"><pre>template &lt;typename T>
void doProcessing(T&amp; w)
{
if (w.size() > 10 &amp;&amp; w != someNastyWidget) {
T temp(w);
temp.normalize();
temp.swap(w);
}
}</pre></td></tr></table><p> </p><ul><li>w가 지원해야 하는 인터페이스는 이 템플릿 안에서 w에 대해 실행되는 연산이 결정<ul><li>암시적 인터페이스</li></ul></li><li>w가 수반되는 함수 호출이 일어날 때 템플릿의 인스턴스화가 일어나는데, 이 시점은 컴파일 도중<ul><li>컴파일 타임 다형성</li></ul></li></ul></li></ul><h1>42. typename의 두 가지 의미를 제대로 파악하자</h1><h3>템플릿 매개변수를 선언할 때, class 및 typename은 서로 바꾸어 써도 무방합니다.</h3><ul><li><p>예시 </p><table class="wysiwyg-macro" data-macro-name="code" data-macro-id="40ad0c2a-a8d9-427b-94e5-f69e409da2e3" data-macro-schema-version="1" style="background-image: url(/plugins/servlet/confluence/placeholder/macro-heading?definition=e2NvZGV9&amp;locale=en_GB&amp;version=2); background-repeat: no-repeat;" data-macro-body-type="PLAIN_TEXT"><tr><td class="wysiwyg-macro-body"><pre>template&lt;class T> class Widget;
template&lt;typename T> class Widget;</pre></td></tr></table><p> </p><ul><li>위는 문제 없는 코드</li></ul></li></ul><h3>중첩 의존 타입 이름을 식별하는 용도에는 반드시 typename을 사용합니다. 단, 중첩 의존 이름이 기본 클래스 리스트에 있거나 멤버 초기화 리스트 내의 기본 클래스 식별자로 있는 경우에는 예외입니다.</h3><ul><li><p>중첩 의존 이름은 기본적으로 타입이 아니라고 가정되므로</p><ul><li>중첩 의존 이름이 타입임을 알려주기 위해서는 typename 키워드를 사용해야 함</li><li><p>예시 </p><table class="wysiwyg-macro" data-macro-name="code" data-macro-id="ef51449f-bca4-4523-b6f0-11a39038d941" data-macro-schema-version="1" style="background-image: url(/plugins/servlet/confluence/placeholder/macro-heading?definition=e2NvZGV9&amp;locale=en_GB&amp;version=2); background-repeat: no-repeat;" data-macro-body-type="PLAIN_TEXT"><tr><td class="wysiwyg-macro-body"><pre>template &lt;class T>
void example(void) {
int a;					// 비의존 이름(non-dependent name)
T b;					// 의존 이름(dependent name)
auto c = T::variable;	// 중첩 의존 이름(nested dependent name)
typename T::type d;		// 중첩 의존 타입 이름(nested dependent type name)
}</pre></td></tr></table></li></ul></li><li>typename은 중첩 의존 이름을 식별하는 데에만 사용할 수 있다<ul><li><p>예시 </p><table class="wysiwyg-macro" data-macro-name="code" data-macro-id="a73480d9-54b1-46d1-82d1-5fff67593b74" data-macro-schema-version="1" style="background-image: url(/plugins/servlet/confluence/placeholder/macro-heading?definition=e2NvZGV9&amp;locale=en_GB&amp;version=2); background-repeat: no-repeat;" data-macro-body-type="PLAIN_TEXT"><tr><td class="wysiwyg-macro-body"><pre>template &lt;class T>
void func(const T&amp; obj);	// typename 쓰면 안 됨.</pre></td></tr></table></li></ul></li><li>중첩 의존 이름이 '문맥상' 타입일 수 밖에 없는 경우에는 typename을 쓰면 안됨<ul><li><p>예시 </p><table class="wysiwyg-macro" data-macro-name="code" data-macro-id="5ce528a7-2c79-4983-8cab-ff2e70dfbeb1" data-macro-schema-version="1" style="background-image: url(/plugins/servlet/confluence/placeholder/macro-heading?definition=e2NvZGV9&amp;locale=en_GB&amp;version=2); background-repeat: no-repeat;" data-macro-body-type="PLAIN_TEXT"><tr><td class="wysiwyg-macro-body"><pre>template &lt;class T>
class Derived :public Base&lt;T>::musttype {
Derived(int val)
: Base&lt;T>::musttype(val)
{}
};</pre></td></tr></table></li></ul></li></ul><h1>43. 템플릿으로 만들어진 기본 클래스 안의 이름에 접근하는 방법을 알아 두자</h1><h3><span style="color: rgb(0,0,0);">파생 클래스 템플릿에서 기본 클래스 템플릿의 이름을 참조할 때는, &quot;this-&gt;&quot;를 접두사로 붙이거나 기본 클래스 한정문을 명시적으로 써 주는 것으로 해결합시다</span></h3><ul><li><p>파생 클래스 템플릿에서 기본 클래스 템플릿 이름을 참조하는 예시 </p><table class="wysiwyg-macro" data-macro-name="code" data-macro-id="17522024-bbe9-4ca3-9216-fd9a88250274" data-macro-schema-version="1" style="background-image: url(/plugins/servlet/confluence/placeholder/macro-heading?definition=e2NvZGV9&amp;locale=en_GB&amp;version=2); background-repeat: no-repeat;" data-macro-body-type="PLAIN_TEXT"><tr><td class="wysiwyg-macro-body"><pre>class MsgInfo { ... };        // 메시지 생성에 사용되는 정보를 담기 위한 클래스
template &lt;typename Company>
class MsgSender {
public:
...                       // 생성자, 소멸자.. 등등
void sendClear(const MsgInfo&amp; info) {
std::string msg;
info로부터 msg를 만듭니다;
 
Company c;
c.sendCleartext(msg);
}
...
};
 
// 여기서 메시지를 보낼 때마다 관련 정보를
// 로그로 남기고 싶어서 파생 클래스를
// 만든다고 가정합니다.
 
template &lt;typename Company>
class LoggingMsgSender: public MsgSender&lt;Company> {
public:
...                                        // 생성자, 소멸자.. 등등
void sendClearMsg(const MsgInfo&amp; info) {
"메시지 전송 전" 정보를 로그에 기록합니다;
 
sendClear(info);                    // 기본 클래스의 함수를 호출하는데, 이 코드는 컴파일되지 않는다
 
"메시지 전송 후" 정보를 로그에 기록합니다;
}
...
};
 
</pre></td></tr></table></li><li>해결 방안<ul><li><p>기본 클래스 함수를 호출할 때 this-&gt; 를 붙인다 </p><table class="wysiwyg-macro" data-macro-name="code" data-macro-id="ca819aef-c773-48c3-9fc7-0510fdcf9f25" data-macro-schema-version="1" style="background-image: url(/plugins/servlet/confluence/placeholder/macro-heading?definition=e2NvZGV9&amp;locale=en_GB&amp;version=2); background-repeat: no-repeat;" data-macro-body-type="PLAIN_TEXT"><tr><td class="wysiwyg-macro-body"><pre>template &lt;typename Company>
class LoggingMsgSender: public MsgSender&lt;Company> {
public:
...
void sendClearMsg(const MsgInfo&amp; info) {
"메시지 전송 전" 정보를 로그에 기록합니다;
 
this->sendClear(info);                // sendClear가 상속되는 것으로 가정한다
"메시지 전송 후" 정보를 로그에 기록합니다;
}
...
};</pre></td></tr></table></li><li><p>using 선언을 사용해 기본 클래스의 함수임을 알린다</p><table class="wysiwyg-macro" data-macro-name="code" data-macro-id="83e4d347-750a-4f77-b871-d8c75bfac662" data-macro-schema-version="1" style="background-image: url(/plugins/servlet/confluence/placeholder/macro-heading?definition=e2NvZGV9&amp;locale=en_GB&amp;version=2); background-repeat: no-repeat;" data-macro-body-type="PLAIN_TEXT"><tr><td class="wysiwyg-macro-body"><pre>template &lt;typename Company>
class LoggingMsgSender: public MsgSender&lt;Company> {
public:
using MsgSender&lt;Company>::sendClear;    // 컴파일러에게 sendClear 함수가 기본 클래스에 있다고 가정하라고 알려준다
...
void sendClearMsg(const MsgInfo&amp; info) {
...
sendClear(info);                    // sendClear가 상속되는 것으로 가정한다
...
}
...
};</pre></td></tr></table><p> </p><ul><li><p>using BaseClass&lt;&gt;::Func(); </p></li></ul></li><li><p>명시적으로 기본 클래스의 함수임을 지정 </p><table class="wysiwyg-macro" data-macro-name="code" data-macro-id="3a08d485-5b05-43fb-bff7-5a620ed190f7" data-macro-schema-version="1" style="background-image: url(/plugins/servlet/confluence/placeholder/macro-heading?definition=e2NvZGV9&amp;locale=en_GB&amp;version=2); background-repeat: no-repeat;" data-macro-body-type="PLAIN_TEXT"><tr><td class="wysiwyg-macro-body"><pre>template &lt;typename Company>
class LoggingMsgSender: public MsgSender&lt;Company> {
public:
...
void sendClearMsg(const MsgInfo&amp; info) {
...
MsgSender&lt;Company>::sendClear(info);    // sendClear함수가 상속되는 것으로 가정한다
...
}
...
};</pre></td></tr></table><ul><li><p>BaseClass&lt;&gt;::Func()</p></li><li>이 방법은 비추천<ul><li>호출되는 함수가 가상 함수인 경우에는, 이런 식으로 명시적 한정을 해 버리면 가상 함수 바인딩(동적 바인딩)이 무시된다</li></ul></li></ul></li></ul></li></ul><h1>44. 매개변수에 독립적인 코드는 템플릿으로부터 분리시키자</h1><p> </p><h3>템플릿을 사용하면 비슷비슷한 클래스와 함수가 여러 벌 만들어집니다. 따라서 템플릿 매개변수에 종속되지 않는 템플릿 코드는 비대화의 원인이 됩니다.</h3><p> </p><ul><li><p>템플릿이 여러번 인스턴스화될 때 일어날 코드 중복을 알아채고 공통적인 부분을 분리해서 템플릿으로부터 빼내야한다.</p></li></ul><h3>비타입 템플릿 매개변수로 생기는 코드 비대화의 경우, 템플릿 매개변수를 함수 매개변수 혹은 클래스 데이터 멤버로 대체함으로써 비대화를 종종 없앨 수 있습니다.</h3><ul><li><p>예시 </p><table class="wysiwyg-macro" data-macro-name="code" data-macro-id="fc4fb122-a177-4c50-b20f-989b322271e6" data-macro-schema-version="1" style="background-image: url(/plugins/servlet/confluence/placeholder/macro-heading?definition=e2NvZGV9&amp;locale=en_GB&amp;version=2); background-repeat: no-repeat;" data-macro-body-type="PLAIN_TEXT"><tr><td class="wysiwyg-macro-body"><pre>template &lt;typename T,std::size_t n>        // T 타입의 객체를 원소로 하는 n행 n열의행렬을 나타내는 템플릿.
class SquareMatrix {
public:
...
void invert(void);        // 주어진 행렬을 그 저장공간에서 역행렬로 만든다
};
 
SquareMatrix&lt;double, 5> sm1;
...
sm1.invert();                // SquareMatrix&lt;double, 5>::invert 호출
 
SquareMatrix&lt;double, 10> sm2;
...
sm2.invert();                // SquareMatrix&lt;double, 10>::invert 호출</pre></td></tr></table><p> </p><ul><li>위 코드에서 두 invert 함수는 행렬의 크기를 제외하고 같은 코드로 이뤄져 있을 것</li></ul></li><li><p>해결 시도</p><table class="wysiwyg-macro" data-macro-name="code" data-macro-id="0b097708-4788-47c5-9fc2-52268582e96c" data-macro-schema-version="1" style="background-image: url(/plugins/servlet/confluence/placeholder/macro-heading?definition=e2NvZGV9&amp;locale=en_GB&amp;version=2); background-repeat: no-repeat;" data-macro-body-type="PLAIN_TEXT"><tr><td class="wysiwyg-macro-body"><pre>template &lt;typename T>                    // 정방행렬에 대해 쓸 수 있는 크기에 독립적인 기본 클래스
class SquareMatrixBase {
protected:
...
void invert(std::size_t matrixsize);// 주어진 크기의 행렬을 역행렬로 만든다
...
};
 
template &lt;typename T, std::size_t n>
class SquareMatrix: private SquareMatrixBase&lt;T> {
private:
using SquareMatrixBase&lt;T>::invert;    // 기본 클래스의 invert가 가려지는 것을 막기 위한 문장입니다.(항목 33 참고)
public:
...
void invert(void) {                    // invert의 기본 클래스 버전에 대해 인라인 호출 수행
this->invert(n);
}
};</pre></td></tr></table><p> </p><ul><li>문제점<ul><li>SquareMatrixBase::invert 함수는 자신이 상대할 데이터가 어떤 것인지 알아야 한다</li></ul></li><li>해결방안<ul><li><p>SquareMatrixBase::invert 함수가 매개변수를 하나 더 받도록 만든다 </p><table class="wysiwyg-macro" data-macro-name="code" data-macro-id="b5ef28bb-a1a7-4b6a-b38e-8ce15f71d0fc" data-macro-schema-version="1" style="background-image: url(/plugins/servlet/confluence/placeholder/macro-heading?definition=e2NvZGV9&amp;locale=en_GB&amp;version=2); background-repeat: no-repeat;" data-macro-body-type="PLAIN_TEXT"><tr><td class="wysiwyg-macro-body"><pre>template &lt;typename T>
class SquareMatrixBase {
protected:
SquareMatrixBase(std::size_t n, T *pMem)    // 행렬 크기를 저장하고, 행렬 값에 대한 포인터를 저장
: size(n), pData(pMem) {}
 
void setDataPtr(T *ptr) {
pData = ptr;                            // pData에 다시 대입
}
...
private:
std::size_t size;                            // 행렬의 크기
T *pData;                                    // 행렬 값에 대한 포인터
};</pre></td></tr></table></li><li><p>행렬 값(들)을 담는 메모리에 대한 포인터를 SquareMatrixBase가 저장하게 한다 </p><table class="wysiwyg-macro" data-macro-name="code" data-macro-id="39dbec6e-23f9-403d-a093-1dba259bb8cd" data-macro-schema-version="1" style="background-image: url(/plugins/servlet/confluence/placeholder/macro-heading?definition=e2NvZGV9&amp;locale=en_GB&amp;version=2); background-repeat: no-repeat;" data-macro-body-type="PLAIN_TEXT"><tr><td class="wysiwyg-macro-body"><pre>template &lt;typename T, std::size_t n>
class SquareMatrix: private SquareMatrixBase&lt;T> {
public:
SquareMatrix(void)                    // 행렬 크기(n) 및 데이터 포인터를 기본 클래스로 올려보낸다
: SquareMatrixBase&lt;T>(n, data) {}
...
private:
T data[n * n];
};</pre></td></tr></table><p> </p><ul><li>메모리 할당 방법의 결정 권하닝 파생 클래스 쪽으로 넘어 간다</li></ul></li><li><p>객체 자체의 크기가 커지는게 마음에 들지 않으면 각 데이터를 힙에 둔다 </p><table class="wysiwyg-macro" data-macro-name="code" data-macro-id="996d55b0-e00b-466e-9d09-68e6e0a457a7" data-macro-schema-version="1" style="background-image: url(/plugins/servlet/confluence/placeholder/macro-heading?definition=e2NvZGV9&amp;locale=en_GB&amp;version=2); background-repeat: no-repeat;" data-macro-body-type="PLAIN_TEXT"><tr><td class="wysiwyg-macro-body"><pre>template &lt;typename T, std::size_t n>
class SquareMatrix: private SquareMatrixBase&lt;T> {
public:
SquareMatrix(void)                  // 기본 클래스의 포인터를 널로 설정
: SquareMatrixBase&lt;T>(n, 0),        // 행렬 값의 메모리를 할당
pData(new T[n * n]) {             // 파생 클래스의 포인터에 그 메모리를 물려 놓은 후, 이 포인터의 사본을
this->setDataPtr(pData.get());  // 이 포인터의 사본을 기본 클래스로 올려보낸다
}
...
private:
boost::scoped_array&lt;T> pData;
};</pre></td></tr></table></li></ul></li></ul></li></ul><h3>타입 매개변수로 생기는 코드 비대화의 경우, 동일한 이진 표현구조를 가지고 인스턴스화되는 타입들이 한 가지 함수 구현을 공유하게 만듦으로써 비대화를 감소시킬 수 있습니다.</h3><ul><li><p>list&lt;int*&gt;, list&lt;const int*&gt;, list&lt;SquareMatrix&lt;long, 3&gt;*&gt; 등 과 같은 포인터 타입에 대해, 템플릿은 똑같은 이진 코드를 생성한다</p><ul><li><p>이런 코드의 경우 내부적으로 list&lt;void*&gt;로 동작하는 버전을 호출하는 방법으로 코드 비대화를 줄인다</p></li></ul></li></ul><h1>45. &quot;호환되는 모든 타입&quot;을 받아들이는 데는 멤버 함수 템플릿이 직방!</h1><h3>호환되는 모든 타입을 받아들이는 멤버 함수를 만들려면 멤버 함수 템플릿을 사용합시다.</h3><ul><li><p>예시 </p><table class="wysiwyg-macro" data-macro-name="code" data-macro-id="5f38bd17-9ba1-425b-8509-a547300d066f" data-macro-schema-version="1" style="background-image: url(/plugins/servlet/confluence/placeholder/macro-heading?definition=e2NvZGV9&amp;locale=en_GB&amp;version=2); background-repeat: no-repeat;" data-macro-body-type="PLAIN_TEXT"><tr><td class="wysiwyg-macro-body"><pre>template &lt;class T>
class SmartPointer {
public:
template&lt;class U>
explicit SmartPointer(U *ptr)
: ptr(ptr)
{}
SmartPointer(const SmartPointer &amp;other);
template &lt;class U>
SmartPointer(const SmartPointer&lt;U>&amp; other)
: ptr(other.get())
{}
T* get() const { return ptr; }
...
private:
T* ptr;
};
class Base {};
class Derived : public Base{};
class Base2 {};
int main() {
SmartPointer&lt;Base> a(new Derived);		// 컴파일 성공
SmartPointer&lt;Base2> b(new Base);		// 에러 발생
SmartPointer&lt;Derived> c(new Derived);	// 컴파일 성공
SmartPointer&lt;Base> d = c;				// 컴파일 성공
}</pre></td></tr></table><p> </p><ul><li>이렇게 한 경우 U*에서 T*로 암시적 변환이 가능한 경우에만 컴파일 에러가 나지 않는다</li></ul></li></ul><h3>일반화된 복사 생성 연산과 일반화된 대입 연산을 위해 멤버 템플릿을 선언했다 하더라도, 보통의 복사 생성자와 복사 대입 연산자는 여전히 직접 선언해야 합니다.</h3><ul><li><p>일반화 복사 생성자만 만들고 보통의 복사 생성자를 만들지 않으면, 컴파일러가 보통의 복사 생성자를 만들어 버린다.</p><ul><li><p>이는 일반화 복사 생성자가 보통의 복사 생성자의 역할을 수행할수 있건 없건 상관하지 않고 적용된다</p></li></ul></li></ul><h1>46. 타입 변환이 바람직할 경우에는 비멤버 함수를 클래스 템플릿 안에 정의해 두자</h1><h3>모든 매개변수에 대해 암시적 타입 변환을 지원하는 템플릿과 관계가 있는 함수를 제공하는 클래스 템플릿을 만들려고 한다면, 이런 함수는 클래스 템플릿 안에 프렌드 함수로서 정의합시다.</h3><ul><li><p>템플릿 인자 추론 과정에서는 암시적 타입 변환이 고려되지 않는다</p><ul><li>암시적 타입 변환을 고려하려면 타입을 명확히 알아야하는데 추론 작업 중이기 때문에 당연히 불가능</li><li><p>예시 </p><table class="wysiwyg-macro" data-macro-name="code" data-macro-id="81eb4a1c-e78b-4fd5-8277-8de9ea74370f" data-macro-schema-version="1" style="background-image: url(/plugins/servlet/confluence/placeholder/macro-heading?definition=e2NvZGV9&amp;locale=en_GB&amp;version=2); background-repeat: no-repeat;" data-macro-body-type="PLAIN_TEXT"><tr><td class="wysiwyg-macro-body"><pre>namespace issue {
template &lt;class T>
class Example {
public:
Example(int num);
};
template &lt;class T>
const Example&lt;T> operator*(const Example&lt;T> &amp;lhs, const Example&lt;T> &amp;rhs) {
...
}
void situation() {
Example&lt;int> a(2);
a * 2;	// 컴파일 에러 발생
}
}</pre></td></tr></table></li><li><p>해결 방안 </p><table class="wysiwyg-macro" data-macro-name="code" data-macro-id="1d808390-a2a2-4947-8cb2-bcb910aa2d30" data-macro-schema-version="1" style="background-image: url(/plugins/servlet/confluence/placeholder/macro-heading?definition=e2NvZGV9&amp;locale=en_GB&amp;version=2); background-repeat: no-repeat;" data-macro-body-type="PLAIN_TEXT"><tr><td class="wysiwyg-macro-body"><pre>namespace solution {
template &lt;class T>
class Example {
public:
Example(int num);
friend const Example&lt;T> operator*(const Example&lt;T> &amp;lhs, const Example&lt;T> &amp;rhs) {
...
}
};
void situation() {
Example&lt;int> a(2);
a * 2;
}
}</pre></td></tr></table><p> </p><ul><li>friend를 선언해 비멤버 함수를 클래스 템플릿 안에 담는다<ul><li>클래스 템플릿이 인스턴스화될 때 비멤버 함수도 같이 정의되므로 문제 없음</li></ul></li></ul></li></ul></li></ul><h1>47. 타입에 대한 정보가 필요하다면 특성정보 클래스를 사용하자</h1><h3>특성정보 클래스는 컴파일 도중에 사용할 수 있는 타입 관련 정보를 만들어냅니다. 또한 특성정보 클래스는 템플릿 및 템플릿 특수 버전을 사용하여 구합니다.</h3><ul><li><p>특성 정보 클래스란</p><ul><li>컴파일타임에 주어진 타입의 정보를 얻을 수 있게 하는 클래스<ul><li>예) STL iterator_traits</li></ul></li></ul></li><li>특성 정보 클래스 설계 시<ul><li><p>사용하도록 열어주고 싶은 타입 관련 정보를 확인</p><ul><li><p>반복자라면 반복자 범주 등</p></li></ul></li><li><p>그 정보를 식별하기 위한 이름을 선택</p><ul><li><p>예) iterator_category</p></li></ul></li><li><p>지원하고자 하는 타입 관련 정보를 담은 템플릿 및 그 템플릿의 특수화 버전을 제공</p><ul><li>예) iterator_traits</li></ul></li></ul></li></ul><h3>함수 오버로딩 기법과 결합하여 특성정보 클래스를 사용하면, 컴파일 타임에 결정되는 타입별 if...else 점검문을 구사할 수 있습니다.</h3><ul><li><p>&quot;작업자(worker)&quot; 역할을 맡은 함수 혹은 함수 템플릿(예: doAdvance)을 특성정보 매개변수를 다르게 하여 오버로딩. 그리고 전달되는 해당 특성정보에 맞추어 각 오버로드 버전을 구현 </p><table class="wysiwyg-macro" data-macro-name="code" data-macro-id="5a8bfdc4-c00a-4391-a65b-865892325f16" data-macro-schema-version="1" style="background-image: url(/plugins/servlet/confluence/placeholder/macro-heading?definition=e2NvZGV9&amp;locale=en_GB&amp;version=2); background-repeat: no-repeat;" data-macro-body-type="PLAIN_TEXT"><tr><td class="wysiwyg-macro-body"><pre>// 임의 접근 반복자 버전
template &lt;typename IterT, typename DistT>
void doAdvance(IterT&amp; iter, DistT d, std::random_access_iterator_tag) {
iter += d;
}
 
 
// 양방향 반복자 버전
template &lt;typename IterT, typename DistT>
void doAdvance(IterT&amp; iter, DistT d, std::bidirectional_iterator_tag) {
if (d >= 0) { while (d--) ++iter; }
else { while (d++) --iter; }
}
 
// 입력 반복자 버전
template &lt;typename IterT, typename DistT>
void doAdvance(IterT&amp; iter, DistT d, std::input_iterator_tag) {
if (d &lt; 0) {
throw std::out_of_range("Negative distance");
}
while (d--) ++iter;
}</pre></td></tr></table></li><li><p>작업자를 호출하는 &quot;주작업자(master)&quot; 역할을 맡을 함수 혹은 함수 템플릿(예: advance) 을 만든다. 이때 특성정보 클래스에서 제공되는 정보를 넘겨서 작업자를 호출하도록 구현 </p><table class="wysiwyg-macro" data-macro-name="code" data-macro-id="d0781ed2-b608-4256-bf06-f679a3e6a50e" data-macro-schema-version="1" style="background-image: url(/plugins/servlet/confluence/placeholder/macro-heading?definition=e2NvZGV9&amp;locale=en_GB&amp;version=2); background-repeat: no-repeat;" data-macro-body-type="PLAIN_TEXT"><tr><td class="wysiwyg-macro-body"><pre>template &lt;typename IterT, typename DistT>
void advance(IterT&amp; iter, DistT d) {
doAdvance(
iter, d,
typename std::iterator_traits&lt;IterT>::iterator_category()
);
}</pre></td></tr></table></li></ul><h1>48. 템플릿 메타프로그래밍, 하지 않겠는가?</h1><h3>템플릿 메타프로그래밍(TMP)은 기존 작업을 런타임에서 컴파일 타임으로 전환하는 효과를 냅니다. 따라서 TMP를 쓰면 선행 에러 탐지와 높은 런타임 효율을 손에 거머쥘 수 있습니다.</h3><ul><li><p>치수 단위(dimensional unit)의 정확성 확인</p></li><li><p>행렬 연산의 최적화 </p><table class="wysiwyg-macro" data-macro-name="code" data-macro-id="7c04b206-5e79-4968-b2f2-8fce4c3a8733" data-macro-schema-version="1" style="background-image: url(/plugins/servlet/confluence/placeholder/macro-heading?definition=e2NvZGV9&amp;locale=en_GB&amp;version=2); background-repeat: no-repeat;" data-macro-body-type="PLAIN_TEXT"><tr><td class="wysiwyg-macro-body"><pre>typedef SquareMatrix&lt;double, 10000> BigMatrix;
BigMatrix m1, m2, m3, m4, m5;
...
 
BigMatrix result = m1 * m2 * m3 * m4 * m5;</pre></td></tr></table><p> </p><ul><li>위를 &quot;표현식 템플릿&quot;이라고 한다</li></ul></li></ul><h3>TMP는 정책 선택의 조합에 기반하여 사용자 정의 코드를 생성하는 데 쓸 수 있으며, 또한 특정 타입에 대해 부적절한 코드가 만들어지는 것을 막는 데도 쓸 수 있습니다.</h3><ul><li><p>맞춤식 디자인 패턴 구현의 생성</p></li></ul><h3>TMP 예시</h3><ul style="list-style-type: square;"><li><p>코드 </p><table class="wysiwyg-macro" data-macro-name="code" data-macro-id="6f8689d8-856b-44e8-aacf-ff0819903bc4" data-macro-schema-version="1" style="background-image: url(/plugins/servlet/confluence/placeholder/macro-heading?definition=e2NvZGV9&amp;locale=en_GB&amp;version=2); background-repeat: no-repeat;" data-macro-body-type="PLAIN_TEXT"><tr><td class="wysiwyg-macro-body"><pre>template &lt;unsigned n>		// 일반적인 경우: Factorial&lt;n>의 값은 Factorial&lt;n-1>의 값에 n을 곱해 구한다
struct Factorial {
enum { value = n * Factorial&lt;n-1>::value };
};
 
template &lt;&gt;					// 특수한 경우: Factorial&lt;0>의 값은 1
struct Factorial&lt;0> {
enum { value = 1 };
};
 
int main(void) {
std::cout &lt;&lt; Factorial&lt;5>::value;    // 120을 런타임 계산 없이 출력
std::cout &lt;&lt; Factorial&lt;10>::value;    // 3628800을 런타임 계산 없이 출력
 
return 0;
}</pre></td></tr></table></li></ul><h1><span style="color: rgb(255,0,0);">49. new 처리자의 동작 원리를 제대로 이해하자</span></h1><p>(이건 한 번 더 봐야할 것 같다)</p><h3>set_new_handler 함수를 쓰면 메모리 할당 요청이 만족되지 못했을 때 호출되는 함수를 지정할 수 있습니다.</h3><ul><li><p>new 함수가 메모리 할당 요청을 맞춰주지 못하면 예외를 발생 =&gt; 이에 대비하는 함수가 new 처리자(new-handler)</p></li><li><p>표준 라이브러리에 set_new_handler 함수 선언되어 있다 </p><table class="wysiwyg-macro" data-macro-name="code" data-macro-id="4f4dc59e-c57a-46bb-b0b6-4e274c560aad" data-macro-schema-version="1" style="background-image: url(/plugins/servlet/confluence/placeholder/macro-heading?definition=e2NvZGV9&amp;locale=en_GB&amp;version=2); background-repeat: no-repeat;" data-macro-body-type="PLAIN_TEXT"><tr><td class="wysiwyg-macro-body"><pre>namespace std{
typedef void (*new_handler)();
 
new_handler set_new_handler(new_handler p) throw();
}
 
// 충분한 메모리를 할당하지 못했을 때 호출
void outOfMem() {
std::cerr &lt;&lt; "Unable to satisfy request for memory\n";
std::abort();
}
int main() {
std::set_new_handler(outOfMem);
int *pBigDataArray = new int[1000000000L];
}</pre></td></tr></table></li><li>좋은 new 처리자는 다음 동작 중 하나를 꼭 수행<ul><li><p>사용할 수 있는 메모리를 더 많이 확보한다</p></li><li><p>다른 new 처리자를 설치한다</p></li><li><p>new 처리자의 설치를 제거한다</p></li><li><p>예외를 던진다</p></li><li><p>복귀하지 않는다</p></li></ul></li></ul><h3>예외불가(nothrow) new는 영향력이 제한되어 있습니다. 메모리 할당 자체에만 적용되기 때문입니다. 이후에 호출되는 생성자에서는 얼마든지 예외를 던질 수 있습니다.</h3><ul><li><p>코드 예시 </p><table class="wysiwyg-macro" data-macro-name="code" data-macro-id="42502d64-7fb9-43ce-a7d3-d9fba6ae3c6d" data-macro-schema-version="1" style="background-image: url(/plugins/servlet/confluence/placeholder/macro-heading?definition=e2NvZGV9&amp;locale=en_GB&amp;version=2); background-repeat: no-repeat;" data-macro-body-type="PLAIN_TEXT"><tr><td class="wysiwyg-macro-body"><pre>// 헤더
class Widget{
public:
static std::new_handler set_new_handler(std::new_handler p) throw();
static void * operator new(std::size_t size) throw(std::bad_alloc);
 
private:
static std::new_handler currentHandler;
}
 
// cpp
std::new_handler Widget::currentHandler = 0;
std::new_handler Widget::set_new_handler(std::new_handler p) throw() {
std::new_handler oldHandler = currentHandler;
currentHandler = p;
return oldHandler;
}
 
class NewHandlerHolder{
public:
explicit NewHandlerHolder(std::new_handler nh) : handler(nh) {} // 현재의 new 처리자 획득
~NewHandlerHolder() { std::set_new_handler(handler); } // new 처리자 획득 해제
 
private:
std::new_handler handler;
 
NewHandlerHolder(const NewHandlerHolder&amp;); // 복사 방지 (항목 14 참고)
NewHandlerHolder&amp; operator=(const NewHandlerHolder&amp;);
};
void * Widget::operator new(std::size_t size) throw(std::bad_alloc)
{
// Widget의 new 처리자 설치
NewHandlerHolder h(std::set_new_hander(currentHandler));
 
return ::operator new(size);
}
// 사용 예시
void outOfMem();
Widget::set_new_handler(outOfMem);		// Widget만을 위한 new 처리자 설치
Widget *pw1 = new Widget;				// 메모리 할당 실패시 outOfMem 호출
std::string *ps = new std::string;		// 메모리 할당 실패시 전역 new 처리자(있으면) 호출
Widget::set_new_handler(0);				// Widget 클래스만을 위한 new처리자를 null로 설정
Widget *pw2 = new Widget;				// 메모리 할당 실패 시 바로 예외(Widget 클래스를 위한 new 처리자 함수 없음)</pre></td></tr></table></li></ul><h1><span style="color: rgb(255,0,0);">50. new 및 delete를 언제 바꿔야 좋은 소리를 들을지를 파악해 두자</span></h1><p>(이건 한 번 더 봐야할 것 같다)</p><h3>개발자가 스스로 사용자 정의 new 및 delete를 작성하는 데는 여러 가지 나름대로 타당한 이유가 있습니다. 여기에는 수행 성능을 향상시키려는 목적, 힙 사용 시의 에러를 디버깅하려는 목적, 힙 사용 정보를 수집하려는 목적 등이 포함됩니다.</h3><ul><li><p>잘못된 힙 사용을 탐지하기 위해</p></li><li><p>할당 및 해제 속력을 높이기 위해</p></li><li><p>동적 할당 메모리의 실제 사용에 관한 통계 정보를 수집하기 위해</p></li><li><p>기본 메모리 관리자의 공간 오버헤드를 줄이기 위해</p></li><li><p>적당히 타협한 기본 할당자의 바이트 정렬 동작을 보장하기 위해</p></li><li><p>임의의 관계를 맺고있는 객체들을 한군데에 나란히 모아놓기 위해</p></li><li><p>그때그때 원하는 동작을 수행하도록 하기 위해</p></li></ul><p> </p><h1><span style="color: rgb(255,0,0);">51. new 및 delete를 작성할 때 따라야 할 기존의 관례를 잘 알아 두자</span></h1><h3>관례적으로, operator new 함수는 메모리 할당을 반복해서 시도하는 무한 루프를 가져야 하고, 메모리 할당 요구를 만족시킬 수 없을 때 new처리자를 호출해야 하며, 0바이트에 대한 대책도 있어야 합니다. 클래스 전용 버전은 자신이 할당하기로 예정된 크기보다 더 큰(틀린) 메모리 블록에 대한 요구도 처리해야 합니다.</h3><ul><li><p>사용자 정의 operator new 예시 </p><table class="wysiwyg-macro" data-macro-name="code" data-macro-id="d0e8c6de-4118-4e8c-b1d3-8b86ff8b195b" data-macro-schema-version="1" style="background-image: url(/plugins/servlet/confluence/placeholder/macro-heading?definition=e2NvZGV9&amp;locale=en_GB&amp;version=2); background-repeat: no-repeat;" data-macro-body-type="PLAIN_TEXT"><tr><td class="wysiwyg-macro-body"><pre>void * operator new(std::size_t size) throw(std::bad_alloc) {
using namespace std;
 
if (size == 0) {            // 0바이트 요청이 들어오면 이것을 1바이트 요구로 간주해 처리
size = 1;
}
 
while (true) {
size바이트를 할당해 봅니다;
if ( 할당이 성공 )
return ( 할당된 메모리에 대한 포인터 );
 
// 할당이 실패했을 경우, 현재의 new 처리자 함수가 어느 것으로 설정되어 있는지 찾아내어 처리
new_handler globalHandler = set_new_handler(0);
set_new_handler(globalHandler);
 
if (globalHandler) (*globalHandler)();
else throw std::bad_alloc();
}
}</pre></td></tr></table><p> </p><ul><li><p>위 코드의 문제점 </p><table class="wysiwyg-macro" data-macro-name="code" data-macro-id="d72d33ab-4e69-4ee6-93be-f8ebca48c813" data-macro-schema-version="1" style="background-image: url(/plugins/servlet/confluence/placeholder/macro-heading?definition=e2NvZGV9&amp;locale=en_GB&amp;version=2); background-repeat: no-repeat;" data-macro-body-type="PLAIN_TEXT"><tr><td class="wysiwyg-macro-body"><pre>class Base {
public:
static void * operator new(std::size_t size) throw(std::bad_alloc);
...
};
 
class Derived: public Base        // Derived에서는 operator new가 선언되지 않았으나
{ ... };
 
Derived *p = new Derived;        // Base::operator new가 호출?</pre></td></tr></table><p> </p><ul><li>operator new도 상속 대상이다</li><li>Derived의 크기는 Base보다 클 수 있기 때문에 문제가 발생할 수 있다</li></ul></li><li><p>해결 방안 </p><table class="wysiwyg-macro" data-macro-name="code" data-macro-id="feb891c1-c347-41fe-9b12-0be4858a00f2" data-macro-schema-version="1" style="background-image: url(/plugins/servlet/confluence/placeholder/macro-heading?definition=e2NvZGV9&amp;locale=en_GB&amp;version=2); background-repeat: no-repeat;" data-macro-body-type="PLAIN_TEXT"><tr><td class="wysiwyg-macro-body"><pre>void * Base::operator new(std::size_t size) throw(std::bad_alloc) {
if (size != sizeof(Base))			// "틀린" 크기가 들어오면,
return ::operator new(size);	// 표준 operator new 쪽에서 메모리 할당 요구를 처리하도록 넘긴다
 
...									// 맞는 크기가 들어오면 메모리 할당된 요구를 여기서 처리
}</pre></td></tr></table></li><li><p>0바이트 점검 코드는 sizeof(Base)와 비교하는 곳에서 한꺼번에 처리된다</p><ul><li><p>C++에는 모든 독립 구조(freestanding)의 객체는 반드시 크기가 0을 넘어야 하기 때문</p></li></ul></li></ul></li></ul><h3>operator delete 함수는 널 포인터가 들어왔을 때 아무 일도 하지 않아야 합니다. 클래스 전용 버전의 경우에는 예정 크기보다 더 큰 블록을 처리해야 합니다.</h3><ul><li><p>예시 </p><table class="wysiwyg-macro" data-macro-name="code" data-macro-id="cf468e61-c665-4bd9-85b7-d5c3edd59b8c" data-macro-schema-version="1" style="background-image: url(/plugins/servlet/confluence/placeholder/macro-heading?definition=e2NvZGV9&amp;locale=en_GB&amp;version=2); background-repeat: no-repeat;" data-macro-body-type="PLAIN_TEXT"><tr><td class="wysiwyg-macro-body"><pre>void operator delete(void * rawMemory) throw() {
if (rawMemory == 0) return;        // 널 포인터가 delete되려고 할 경우에는 아무것도 하지 않게 한다
 
rawMemory 가 가리키는 메모리를 해제;
}
 
// 클래스 전용 버전도 new와 마찬가지로 삭제될 메모리의 크기를 점검하는 코드를 넣는다
class Base {
public:
static void * operator new(std::size_t size) throw(std::bad_alloc);
static void operator delete(void *rawMemory, std::size_t size) throw();
...
};
 
void Base::operator delete(void *rawMemory, std::size_t size) throw()
{
if (rawMemory == 0) return;            // 널 포인터에 대한 점검
 
if (size != sizeof(Base)) {            // 크기가 "틀린" 경우 표준 operator delete가 메모리 삭제 요청을 맡도록 처리
::operator delete(rawMemory);
return;
}
 
rawMemory가 가리키는 메모리를 해제;
 
return;
}
 
</pre></td></tr></table></li></ul><h1><span style="color: rgb(255,0,0);">52. 위치지정 new를 작성한다면 위치지정 delete도 같이 준비하자</span></h1><h3>operator new 함수의 위치지정(placement) 버전을 만들 때는, 이 함수와 짝을 이루는 위치지정 버전의 operator delete 함수도 꼭 만들어 주세요. 이 일을 빼먹었다가는, 찾아내기도 힘들며 또 생겼다가 안 생겼다 하는 메모리 누출 현상을 경험하게 됩니다.</h3><ul><li>추가적인 매개변수를 취하는 operator new 함수가 있음에도 그것과 똑같은 추가 매개변수를 받는 operator delete가 짝으로 존재하지 않는다면?<ul><li>이 new에 해당 매개변수를 넘겨서 할당한 메모리를 해제해야하는 상황이 오더라도 어떤 operator delete도 호출되지 않기 때문에 메모리 누출 발생</li></ul></li></ul><h3>new 및 delete의 위치지정 버전을 선언할 때는, 의도한 바도 아닌데 이들의 표준 버전이 가려지는 일이 생기지 않도록 주의해 주세요.</h3><h1>53. 컴파일러 경고를 지나치지 말자</h1><h3>컴파일러 경고를 쉽게 지나치지 맙시다. 여러분의 컴파일러에서 지원하는 최고 경고 수준에도 경고 메시지를 내지 않고 컴파일되는 코드를 만드는 쪽에 전력을 다 하십시오.</h3><h3>컴파일러 경고에 너무 기대는 인생을 지양하십시오. 컴파일러마다 트집을 잡고 경고를 내는 부분들이 천차만별이기 때문입니다. 지금 코드를 다른 컴파일러로 이식하면서 여러분이 익숙해져 있는 경고 메시지가 온 데 간 데 없이 사라질 수도 있습니다.</h3><ul><li><p>코드 예시 </p><table class="wysiwyg-macro" data-macro-name="code" data-macro-id="a88f7c8b-ceca-4aff-90ae-243e7217a678" data-macro-schema-version="1" style="background-image: url(/plugins/servlet/confluence/placeholder/macro-heading?definition=e2NvZGV9&amp;locale=en_GB&amp;version=2); background-repeat: no-repeat;" data-macro-body-type="PLAIN_TEXT"><tr><td class="wysiwyg-macro-body"><pre>class B {
public:
virtual void f(void) const;
};
 
class D: public B {
public:
virtual void f(void);
};</pre></td></tr></table><p> </p><ul><li>컴파일러에 따라 위 코드가 경고를 띄우는 경우가 있고 띄우지 않는 경우도 있다..</li></ul></li></ul><h1>54. TR1을 포함한 표준 라이브러리 구성요소와 편안한 친구가 되자</h1><p>TR1? 1차 기술 보고서(Technical Report 1)</p><h3>최초에 상정된 표준 C++ 라이브러리의 주요 구성요소는 STL, iostream, 로케일 등입니다. 여기에는 C89의 표준 라이브러리도 포함되어 있습니다.</h3><ul><li><p>표준 템플릿 라이브러리(Standard Template Library: STL)</p><ul><li><p>주요 구성요소로서 컨테이너(vector, string, map 등), 반복자, 알고리즘(find, sort, transform 등), 함수 객체(less, greater 등) 외에 이런저런 컨테이너 어댑터와 함수 객체 어댑터(stack, priority_queue, mem_fun, not1 등)가 있습니다.</p></li></ul></li><li><p>iostream</p><ul><li><p>사용자 정의 버퍼링, 국제화 기능이 가능한 입출력을 지원하며, 그 외에 cin, cout, cerr, clog 등의 사전정의 객체를 지원합니다.</p></li></ul></li><li><p>국제화 지원</p><ul><li><p>여러 로케일(locale)을 활성화시킬 수 있는 기능이 포함되어 있습니다. 또한 wchar_t 등의 타입(대개 16비트/문자) 및 wstring(wchar_t 타입으로 정의한 string)을 쓰면 유니코드를 사용할 수 있습니다.</p></li></ul></li><li><p>수치 처리 지원</p><ul><li><p>복소수를 나타내는 템플릿(complex) 및 수치 배열을 나타내는 템플릿(valarray)이 여기에 해당됩니다.</p></li></ul></li><li><p>예외 클래스 계통</p><ul><li><p>최상위 클래스인 exception 및 이것으로부터 갈라져 나온 파생 클래스들, 예를 들어 logic_error 및 runtime_error 등이 여기에 포함됩니다.</p></li></ul></li><li><p>C89의 표준 라이브러리</p><ul><li><p>1989년 버전의 C에 포함된 표준 라이브러리는 전부 C++에도 들어 있습니다.</p></li></ul></li></ul><h3>TR1이 도입되면서 추가된 것은 스마트 포인터(tr1::shared_prt 등), 일반화 함수 포인터(tr1::function), 해시 기반 컨테이너, 정규 표현식 그리고 그 외의 10개 구성요소입니다.</h3><ul><li><p>스마트 포인터(smart pointer)</p><ul><li><p>tr1::shared_prt, tr1::weak_ptr이 여기에 해당합니다. shared_prt은 비순환형 자료구조 내에 자원의 누출을 방지하는 용도로 적합합니다. 순환형이 되는 경우 순환 구조 때문에 각 개체의 참조 카운트가 0이 되지 않는 현상이 생길 수 있습니다. 이럴때 사용하는 것이 weak_ptr 입니다. weak_ptr은 참초 카운팅에는 영향을 주지 않기 때문에, 어떤 객체를 물고 있는 마지막 shared_prt이 소멸될 때 weak_ptr이 그 객체를 물고 있더라도 객체는 소멸됩니다. 단 이 경우 weak_ptr은 무효상태(invalid)로 표시됩니다.</p></li></ul></li><li><p>tr1::function</p><ul><li><p>어떤 함수가 가진 시그너처와 호환되는 시그너처를 갖는 <strong>함수호출성 개체(callable entity)</strong>의 표현을 가능하게 해 주는 템플릿입니다. 보통 int를 받고 string을 반환하는 콜백 함수를 등록하도록 만들고 싶으면 다음과 같이 합니다. </p><table class="wysiwyg-macro" data-macro-name="code" data-macro-id="3efb4fb5-06d2-4536-85c3-12bc5d8dca60" data-macro-schema-version="1" style="background-image: url(/plugins/servlet/confluence/placeholder/macro-heading?definition=e2NvZGV9&amp;locale=en_GB&amp;version=2); background-repeat: no-repeat;" data-macro-body-type="PLAIN_TEXT"><tr><td class="wysiwyg-macro-body"><pre>void registerCallback(std::string func(int));</pre></td></tr></table></li><li><p>매개변수 이름으로 쓰인 func는 사실 없어도 되는 선택사항이므로, 다음과 같이 쓸 수도 있습니다. </p><table class="wysiwyg-macro" data-macro-name="code" data-macro-id="2e79ff69-d9e4-4698-b24a-cfbdfb1ae2c5" data-macro-schema-version="1" style="background-image: url(/plugins/servlet/confluence/placeholder/macro-heading?definition=e2NvZGV9&amp;locale=en_GB&amp;version=2); background-repeat: no-repeat;" data-macro-body-type="PLAIN_TEXT"><tr><td class="wysiwyg-macro-body"><pre>void registerCallback(std::string (int));</pre></td></tr></table></li><li><p>여기서 매개변수 타입에 해당하는 &quot;std::string (int)&quot; 부분이 바로 함수 시그너처. 여기서 tr1::function을 사용하면 훨씬 융통성 있게 만들어진다</p><table class="wysiwyg-macro" data-macro-name="code" data-macro-id="668ae058-9010-4cdd-b21d-cd3279f733df" data-macro-schema-version="1" style="background-image: url(/plugins/servlet/confluence/placeholder/macro-heading?definition=e2NvZGV9&amp;locale=en_GB&amp;version=2); background-repeat: no-repeat;" data-macro-body-type="PLAIN_TEXT"><tr><td class="wysiwyg-macro-body"><pre>void registerCallback(std::tr1::function &lt;std::string (int)> func);</pre></td></tr></table></li></ul></li><li><p>tr1::bind</p><ul><li><p>현역 STL 바인더로 잘 쓰이고 있는 bind1st 및 bind2nd와 똑같이 동작함은 물론, 그보다 훨씬 더 많은 기능이 있는 범용 바인더 입니다. TR1 이전의 바인더들과 달리 tr1::bind는 상수 멤버 함수 및 비상수 멤버 함수에 상관없이 동작합니다. 또한 참조로 전달되는 매개변수에 대해서도 동작합니다. 마지막으로 외부 보조 없이도 함수 포인터를 자체적으로 다룰 수 있습니다. 항목 35를 보시면 사용 예를 확인하실 수 있습니다.</p></li></ul></li><li><p>해시 테이블(hash table)</p><ul><li><p>세트·멀티세트·맵·멀티맵을 구현하는 데 이 해시 테이블이 쓰였습니다. 이들 각각의 인터페이스는 똑같은 이름을 갖는 TR1 이전의 연관 컨테이너의 인터페이스를 본떠서 만들어졌습니다. 각각의 이름은 tr1::unordered_set, tr1::unordered_multiset, tr1::unordered_map, tr1::unordered_multimap 인데 set, multiset, map, multimap에 저장되는 원소와 달리, 원소가 저장되는 순서를 예측할 수 없다는 점을 강조하는 듯한 인상이 팍팍 풍깁니다.</p></li></ul></li><li><p>정규 표현식(regular expression)</p><ul><li><p>정규 표현식 기반의 탐색과 문자열에 대한 대체 연산이 가능하며, 일치되는 원소들 사이의 순회도 지원합니다.</p></li></ul></li><li><p>투플(tuple)</p><ul><li><p>pair 템플릿의 신세대 버전. pair의 경우에는 두 개만 담을 수 있지만, tuple 객체는 몇 개라도 담을 수 있습니다.</p></li></ul></li><li><p>tr1::array</p><ul><li><p>근본부터 &quot;STL스럽게 된&quot; 배열입니다. 다시 말해 begin 및 end 등의 멤버 함수를 지원하는 배열입니다. tr1::array 객체의 크기는 컴파일 과정에서 고정됩니다(동적 메모리를 쓰지 않는다는 뜻이죠).</p></li></ul></li><li><p>tr1::mem_fn</p><ul><li><p>멤버 함수 포인터를 적응시키는(adapt) 용도에 쓸 수 있는, 문법적으로 천하통일을 이룬 템플릿. C++98의 mem_fun 및 mem_fun_ref를 그대로 껴안음과 동시에 기능을 확장하였습니다.</p></li></ul></li><li><p>tr1::reference_wrapper</p><ul><li><p>기존의 참조자가 객체처럼 행세할 수 있도록 만들어 주는 템플릿입니다. 무엇보다, 이것을 사용하면 참조자를 담은 것처럼 동작하는 컨테이너를 만들 수 있다는 점이 가장 큽니다(컨테이너는 객체 혹은 포인터만 담을 수 있습니다).</p></li></ul></li><li><p>난수 발생</p><ul><li><p>C++가 C 표준 라이브러리로부터 물려받은 rand 함수보다 몇 배는 우수한 난수 발생 기능입니다.</p></li></ul></li><li><p>특수 용도의 수학 함수</p><ul><li><p>라게르(Laguerre) 다항식, 베셀(Bessel) 함수, 완전 타원 적분(complete elliptic integral) 등이며 그 외에도 많이 있습니다.</p></li></ul></li><li><p>C99 호환성 확장 기능</p><ul><li><p>C99의 새로운 라이브러리를 C++로 가져올 목적으로 설계된 함수 및 템플릿 모음</p></li></ul></li><li><p>타입 특성정보(type traits)</p><ul><li><p>주어진 타입에 대한 컴파일 타임 정보를 제공하는 특성정보 클래스(항목 47 참조)의 모음입니다. 어떤 T타입에 대해 TR1의 타입 특성정보 기능을 적용하면, T가 기본제공 타입인지, 가상 소멸자를 지원하는지, 공백 클래스(항목 39 참조)인지, 다른 U타입으로 암시적 변환이 가능한지 등의 정보를 들추어낼 수 있습니다. 심지어, 주어진 타입의 적절한 바이트 정렬까지 잡아내어 줍니다.</p></li></ul></li><li><p>tr1::result_of</p><ul><li><p>어떤 함수 호출의 반환 타입을 추론해 주는 템플릿입니다. 이런저런 복잡한 사정 때문에 반환 타입은 그 함수의 매개변수 타입에 따라 달라질 수 있습니다. tr1::result_of 템플릿을 쓰면 함수 반환 타입을 쉽게 참조할 수 있습니다.</p></li></ul></li></ul><h3>TR1 자체는 단순히 명세서일 뿐입니다. TR1의 기능을 사용하기 위해서는 명세를 구현한 코드를 구해야 합니다. TR1 구현을 구할 수 있는 자료처 중 한 군데가 바로 부스트입니다.</h3><ul><li><p>부스트의 TR1 스러운 라이브러리를 쓰려면 다음처럼 꼼수가 가능 </p><table class="wysiwyg-macro" data-macro-name="code" data-macro-id="b4ffbb13-ac64-43db-8a74-5404ee8cd4c8" data-macro-schema-version="1" style="background-image: url(/plugins/servlet/confluence/placeholder/macro-heading?definition=e2NvZGV9&amp;locale=en_GB&amp;version=2); background-repeat: no-repeat;" data-macro-body-type="PLAIN_TEXT"><tr><td class="wysiwyg-macro-body"><pre>namespace std {
namespace tr1 = ::boost; // std::tr1 네임스페이스는 이제 boost 네임스페이스의 별칭으로 설정
}</pre></td></tr></table><p> </p><ul><li>부스트의 라이브러리는 boost 네임스페이스 안에 들어있지만 TR1 구성요소는 std::tr1 네임스페이스 안에 있어야 한다</li></ul></li></ul><h1>55. Boo子有親(부자유친)! 부스트를 늘 여러분 가까이에</h1><h3>부스트는 동료 심사를 거쳐 등록되고 무료로 배포되는 오픈 소스 C++ 라이브러리를 개발하는 모임이자 웹사이트입니다. 또한 C++ 표준화에 있어서 영향력 있는 역할을 맡고 있습니다.</h3><ul><li>포트폴리오 심사 주안점<ul><li>설계와 구현이 얼마나 우수한가</li><li>다른 컴파일러와 운영체제들에 맞추어 이식할 수 있는 코드인가?</li><li>이 라이브러리가 도움을 줄 수 있는 특정 분야 종사자들에게 쓸모가 있는가?</li><li>문서화가 명료하고, 완전하고, 정확한가?</li></ul></li></ul><h3>부스트에서 배포되는 라이브러리들 중엔 TR1 구성요소에 들어간 것도 있지만, 그 외에 다른 라이브러리들도 아주 많습니다.</h3><ul><li><p>문자열 및 텍스트 처리</p><ul><li><p>주요 구성요소로 타입 안전성을 갖춘 printf 비슷한 서식화 기능, 정규 표현식(TR1에 있는 바로 그 정규 표현식이 이것에서 나왔습니다. 항목 54 참조) 및 토큰화와 구문분석 기능이 있습니다.</p></li></ul></li><li><p>컨테이너</p><ul><li><p>STL 양식의 인터페이스를 제공하는 고정 크기 배열(항목 54 참조), 가변 크기 비트세트, 다차원 배열 등이 포함되어 있습니다.</p></li></ul></li><li><p>함수 객체 및 고차(higher-order) 프로그래밍</p><ul><li><p>TR1의 기능을 구현하는 데 사용된 몇 개의 기반 라이브러리가 여기에 해당됩니다. 재밌는 라이브러리 하나를 소개하면 람다(Lambda) 라이브러리를 들 수 있습니다. 이 라이브러리는 별도의 준비 없이 즉석해서 함수 객체를 생성해 주는 기막힌 기능을 제공합니다.</p></li><li><p>예시 </p><table class="wysiwyg-macro" data-macro-name="code" data-macro-id="380f10cf-c202-43e0-8951-152c14db456f" data-macro-schema-version="1" style="background-image: url(/plugins/servlet/confluence/placeholder/macro-heading?definition=e2NvZGV9&amp;locale=en_GB&amp;version=2); background-repeat: no-repeat;" data-macro-body-type="PLAIN_TEXT"><tr><td class="wysiwyg-macro-body"><pre>// boost::lambda의 기능을 쓸 수 있도록 만든다
using namespace boost::lambda;
 
std::vector&lt;int> v;
...
// v 안에 들어있는 각각의 원소 x에 대해 x*2+10을 출력
// "_1"은 Lambda 라이브러리에서 사용하는, '현재 원소'를 뜻하는 자리채움자
std::for_each(v.begin(), v.end(), std::cout &lt;&lt; _1 * 2 + 10 &lt;&lt; "\n");</pre></td></tr></table></li></ul></li><li><p>일반화 프로그래밍</p><ul><li><p>매우 다양한(많은) 특성정보(traits) 클래스를 만나실 수 있습니다(특성정보에 대한 자세한 이야기는 항목 47에서 확인하세요).</p></li></ul></li><li><p>템플릿 메타프로그래밍(TMP, 항목 48 참조)</p><ul><li><p>컴파일 타임 단정문, 부스트 MPL 라이브러리 등이 여기에 포함됩니다. MPL 에서 한가지 꼽는다면 타입 등의 컴파일 타임 개체를 STL스러운 자료구조로 관리할 수 있도록 지원 한다는 것입니다. 역시 예제를 보시죠.</p></li><li><p>예시 </p><table class="wysiwyg-macro" data-macro-name="code" data-macro-id="6a80f2fe-e280-4a43-86c5-cb1178c045f6" data-macro-schema-version="1" style="background-image: url(/plugins/servlet/confluence/placeholder/macro-heading?definition=e2NvZGV9&amp;locale=en_GB&amp;version=2); background-repeat: no-repeat;" data-macro-body-type="PLAIN_TEXT"><tr><td class="wysiwyg-macro-body"><pre>// 세 개의 타입(float, double, long double)을 담는 컴파일 타임 컨테이너를 list 비슷하게 만들고, 이것을 "floats"라고 부른다
typedef boost::mpl::list&lt;float, double, long double> floats;

// 기존의 "floats"에 들어 있는 타입 집합은 물론이고 그 집합의 앞에 "int"가 삽입된 새로운 타입 리스트를 만들고, 이것을 "types"라고 부른다
typedef boost::mpl::push_front&lt;floats, int>::type types;</pre></td></tr></table><p> </p><ul><li>타입을 담아 관리할 수 있는 이런 컨테이너(타입리스트(typelist)라고 알려진) 덕택에, 정말 강력하고 많은 주목을 받고 있는 TMP의 무궁무진한 활용이 더욱 쉬워졌다</li></ul></li></ul></li><li><p>수학 및 수치 조작</p><ul><li><p>유리수, 4원수(quaternion) 및 8원수(octonion), 최대 공약수 및 최소 공배수, 난수(TR1의 그 난수 기능에 지대한 영향을 준 라이브러리) 등이 포함됩니다.</p></li></ul></li><li><p>정확성 유지 및 테스트</p><ul><li><p>암시적 템플릿 인터페이스(항목 41 참조)를 형식화해 주는 라이브러리와 테스트 우선 프로그래밍을 가능하게 해 주는 라이브러리가 있습니다.</p></li></ul></li><li><p>자료구조</p><ul><li><p>타입 안전성을 갖춘 공용체(크기와 쓰임이 가지가지인 &quot;어떤&quot; 타입도 담을 수 있는 자료구조), 그리고 TR1에서 지원하는 것의 뿌리격인 바로 그 투플 라이브러리(항목 54 참조)가 이 범주에 들어갑니다.</p></li></ul></li><li><p>타 언어와의 연동 지원</p><ul><li><p>C++와 파이썬 사이의 걸림돌 없는 상호운용을 가능하게 하는 라이브러리도 지원합니다.</p></li></ul></li><li><p>메모리</p><ul><li><p>고성능의 크기 고정 할당자를 지원하는 풀(Pool) 라이브러리(항목 50 참조) TR1에도 (일부) 포함된 가지각색의 스마트 포인터(항목 13 참조)가 이 범주에 들어갑니다. TR1에 속하지 않은 스마트 포인터 중 하나가 scoped_array 입니다. 동적으로 할당된 배열에 대해 동작하는 auto_ptr 같은 스마트 포인터라고 보시면 되겠는데요, 항목 44에서 살짝 구경하실 수 있습니다.</p></li></ul></li><li><p>기타</p><ul><li><p>CRC 점검, 날짜 및 시간 조작, 파일 시스템 횡단 등을 지원하는 라이브러리가 주요 구성요소입니다.</p></li></ul></li></ul><p> </p>
<p>&nbsp;</p>
</body>
</html>
    </body>
</html>
