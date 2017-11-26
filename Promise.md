## Promise
아직 계산되지 않은 값에 대해 수행할 작업을 예약 및 알림.

### 구문
var promise = new Promise(function(resolve, reject) { ... });

* promise - 프라미스가 할당되는 변수 이름
* resolve - 프라미스가 성공적으로 완료되었음을 나타내기 위해 실행되는 함수
* reject - 프라미스가 거부되었음을 나타내기 위해 실행되는 함수

### 상태
* 보류됨(pending) - 처리되거나 거부되지 않음
* 처리됨(fulfilled) - 프라미스 관련 작업이 성공
* 거부됨(rejected) - 프라미스 관련 작업이 실패
* 해결됨(settled) - 처리되거나 거부

### 메서드
.then - 프라미스 처리 시 수행할 작업을 지정
.catch - 프라미스 거부 시 수행할 작업을 지정

참고 : http://programmingsummaries.tistory.com/325

## async, await
참고 : https://developers.google.com/web/fundamentals/primers/async-functions?hl=ko
