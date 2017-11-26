## scope란
유효범위로 유효범위 안에 변수와 함수가 존재하며 접근성과 생존기간을 뜻함.

### scope 종류
* 전역 유효범위(Global Scope) : 스크립트 전체에서 참조
* 지역 유효범위(Local Scope) : 정의된 함수안에서만 참조

      //전역 스코프
       function globalScope(){
           var scope = 30;
           console.log(scope);
       
           //지역 스코프
           function localScope(){
               var scope = 30;
               console.log(scope);
           }
       }


### scope 특징
* 함수 단위로 정의 : 여러개의 변수를 참조할 때 가장 가까운 범위의 변수를 참조함.
* var 키워드 생략 : 전역 변수로 선언됩니다.
* 렉시콜 scope에 따른다 : 함수의 호출과 상관없이 정의된 위치에서 따라 scope가 결정된다.

### 호이스팅

다른 프로그래밍 언어의 경우 선언문 전에 호출됐을때 에러가 난다. 하지만 자바스크립트의 경우 변수 선언문이 유효범위 안에 제일 상단부로 끌어올려지게 되고 선언문에 있던 자리에서 초기화가 이루어지는 결과를 갖는다.


    function showName() {
         console.log("First Name : " + name);
         var name = "youngju";
         console.log("Last Name : " + name);
    }
    showName();

    // First Name : undefined
    // Last Name : youngju
    // First Name이 undefined인 이유는 지역변수 name이 호이스트 되었기 때문입니다.

스크립트 엔진 해석

    function showName() {
         var name; // name 변수는 호이스트 되었습니다. 할당은 이후에 발생하기 때문에, 이 시점에 name의 값은 undefined 입니다.
         console.log("First name : " + name); // First Name : undefined
         name = "youngju"; // name에 값이 할당 되었습니다.
         console.log("Last Name : " + name); // Last Name : youngju
    }

* 함수 선언문 형태로 정의한 함수에서만 발생
* 함수 표현식, 생성자 함수에서는 발생하지 않음

### 실행컨텍스트

함수를 호출할때 해당 함수의 호출정보(함수내 지역변수, 인자값 등)를 차곡차곡 쌓여있는 스택을 의미

실행컨텍스트 생성과정
- 활성객체와 변수객체 : arguments객체와 변수등
- 스코프체인 : 유효 범위
- this 객체 : 현재 실행컨텍스트를 포함하는 객체

@ this 바인딩 
1. 메서드 내부 코드에서 사용된 this는 해당 메서드를 호출한 객체로 바인딩
2. 함수를 호출하면 해당 함수 내부 코드에서 사용된 this는 전역 객체(window 객체)에 바인딩
3. 내부 함수의 this는 전역 객체(window 객체)에 바인딩
4. 생성자 함수 this는 새로 생성되는 빈 객체에 바인딩

### Scope Chain

함수가 중첩함수일때 하위함수가 실행되는 동안 참조하는 상위함수의 변수 또는 함수의 메모리를 참조.

스코프 체인 = 현재 실행 컨텍스트의 변수 객체 + 상위 컨텍스트의 스코프체인


참고 : http://www.nextree.co.kr/p7363/