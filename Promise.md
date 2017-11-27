## Promise
아직 계산되지 않은 값에 대해 수행할 작업을 예약

### 구문
var promise = new Promise(function(resolve, reject) { ... });

### 매개변수
* resolve - 프라미스가 성공적으로 완료되었음을 나타내기 위해 실행되는 함수
* reject - 프라미스가 거부되었음을 나타내기 위해 실행되는 함수

### 상태
* 보류됨(pending) - 처리되거나 거부되지 않음
* 처리됨(fulfilled) - 프라미스 관련 작업이 성공
* 거부됨(rejected) - 프라미스 관련 작업이 실패
* 해결됨(settled) - 처리되거나 거부

### 메서드
* .then - 프라미스 처리 시 수행할 작업을 지정
* .catch - 프라미스 거부 시 수행할 작업을 지정

_예제) promise 선언과 실행_
```
//Promise 선언
var _promise = function (param) {
	return new Promise(function (resolve, reject) {

		// 비동기를 표현하기 위해 setTimeout 함수를 사용 
		window.setTimeout(function () {

			// 파라메터가 참이면, 
			if (param) {
			    // 해결됨 
			    resolve("해결 완료");
			}
			// 파라메터가 거짓이면, 
			else {
			    // 실패 
			    reject(Error("실패!!"));
			}
		}, 3000);
	});
};

//Promise 실행
_promise(true)
.then(function (text) {
    // 성공시
    console.log(text);
}, function (error) {
    // 실패시 
    console.error(error);
});
```

_예제) .cath_
```
function timeout(duration) {
    return new Promise(function(resolve, reject) {
        setTimeout(reject, duration);
    });
}

var p = timeout(5000).then(function () {
    console.log("성공");
}).catch(function() {
    console.log("error!");
})
```
timeout 호출은 5초 후에 반환되며 프라미스가 거부되어 .catch 함수가 실행된다

### .all
여러개의 비동기 작업이 모두 완료 되었을때 작업을 진행.

```
var promise1 = new Promise(function (resolve, reject) {
  window.setTimeout(function () {
    console.log("첫번째 Promise 완료");
    resolve("11111");
  }, Math.random() * 20000 + 1000);
});

var promise2 = new Promise(function (resolve, reject) {
  window.setTimeout(function () {
    console.log("두번째 Promise 완료");
    resolve("222222");
  }, Math.random() * 10000 + 1000);
});

Promise.all([promise1, promise2]).then(function (values) {
  console.log("모두 완료됨", values);
});
```
promise1,promise2 두개의 비동기 작업이 모두 완료되어야 "모두 완료됨"이 출력된다.

참고 : http://programmingsummaries.tistory.com/325

## async, await
참고 : https://developers.google.com/web/fundamentals/primers/async-functions?hl=ko
