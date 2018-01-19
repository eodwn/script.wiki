## underscorejs
함수형 자바스크립트 라이브러리.

### Collection
콜렉션(Collections)을 입력 받아 처리하는 유틸 함수.

* _.each(list, iteratee, [context]) : 
콜렉션의 내용을 반복하고 각 요소를 순차적으로 처리.

    <pre>
    _.each([1, 2, 3], alert);
    => 차례대로 각 번호를 알려줌</pre>

* _.map(list, iteratee, [context]) : list의 각 값을 매핑하여 새로운 값 배열을 만듬.

    <pre>
    _.map ([1, 2, 3], function (num) {return num * 3;});
    => [3, 6, 9]</pre>

* _.reduce(list, iteratee, [memo], [context]) : 값 목록 을 하나의 값으로 요약.

    <pre>
    var sum = _.reduce([1, 2, 3], function(memo, num){ return memo + num; }, 0);
    => 6</pre>

* _.reduceRight(list, iteratee, [memo], [context]) : 

    <pre>
    var list = [[0, 1], [2, 3], [4, 5]];
    var flat = _.reduceRight(list, function(a, b) { return a.concat(b); }, []);
    => [4, 5, 2, 3, 0, 1]</pre>

* _.find(list, predicate, [context]) : 찾기 조건에 해당하는 콜렉션의 첫번째 값을 반환, 전체 목록을 탐색하지 않음.

    <pre>
    var even = _.find ([1, 2, 3, 4, 5, 6], function (num) {return num % 2 == 0;});
    => 2</pre>

* _.filter(list, predicate, [context]) : 찾기 조건에 해당하는 모든 값의 배열을 반환.

    <pre>
    var evens = _.filter ([1, 2, 3, 4, 5, 6], function (num) {return num % 2 == 0}};
    => [2, 4, 6]</pre>

* _.where(list, properties) : 속성에 나열된 모든 키 - 값 쌍을 포함하는 모든 값의 배열을 반환.

    <pre>
    _.where(listOfPlays, {author: "Shakespeare", year: 1611});
    => [{title: "Cymbeline", author: "Shakespeare", year: 1611}</pre>

* _.findWhere(list, properties) : 프로퍼티 인자를 포함하는 콜랙션내 첫번째 오프젝트를 반환.

    <pre>
    _.findWhere(publicServicePulitzers, {newsroom: "The New York Times"});
    => {year: 1918, newsroom: "The New York Times",
        reason: "For its public service in publishing in full so many official reports,
                 documents and speeches by European statesmen relating to the progress and
                 conduct of the war."
       }</pre>

* _.reject(list, predicate, [context]) : 찾기 조건에 해당하지 않는 콜렉션의 모든 값을 반환. <-> filter

    <pre>
    var odds = _.reject ([1, 2, 3, 4, 5, 6], function (num) {return num % 2 == 0}};
    => [1, 3, 5]</pre>

* _.every(list, [predicate], [context]) : 콜랙션내 값들이 조건에 모두 통과되는 경우에만 true를 반환.

    <pre>
    _.every ([2, 4, 5], function (num) {return num % 2 == 0;});
    => false </pre>

* _.some(list, [predicate], [context]) : 콜랙션내 값 중 하나라도 조건에 통과되는 경우에 true를 반환.
    <pre>
    _.some ([null, 0, 'yes', false]);
    => true</pre>

* _.contains(list, value, [fromIndex]) : 콜랙션내 값중 동일한 값이 존재하는 경우에 true를 반환.

    <pre>
    _.contains([1, 2, 3], 3);
    => true</pre>

* _.invoke(list, methodName, *arguments) : 콜랙션을 인자로 넘겨받은 함수명을 가진 함수에 넘겨 호출.

    <pre>
    _.invoke([[5, 1, 7], [3, 2, 1]], 'sort');
    => [[1, 5, 7], [1, 2, 3]]</pre>

* _.pluck(list, propertyName) : propertyName과 동일한 콜렉션에 포함된 오브젝트의 key에 해당하는 value를 반환.

    <pre>
    var stooges = [{name: 'moe', age: 40}, {name: 'larry', age: 50}, {name: 'curly', age: 60}];
    _.pluck(stooges, 'name');
    => ["moe", "larry", "curly"]</pre>

* _.max(list, [iteratee], [context]) : 가장 큰 값을 가진 객체를 반환.

    <pre>
    var stooges = [{name: 'moe', age: 40}, {name: 'larry', age: 50}, {name: 'curly', age: 60}];
    _.max(stooges, function(stooge){ return stooge.age; });
    => {name: 'curly', age: 60};</pre>

* _.min(list, [iteratee], [context]) : 가장 작은 값을 가진 객체를 반환.

    <pre>
    var numbers = [10, 5, 100, 2, 1000];
    _.min(numbers);
    => 2</pre>

* _.sortBy(list, iteratee, [context]) : 입력받은 조건으로 정렬하여 반환.

    <pre>
    var stooges = [{name: 'moe', age: 40}, {name: 'larry', age: 50}, {name: 'curly', age: 60}];
    _.sortBy(stooges, 'name');
    => [{name: 'curly', age: 60}, {name: 'larry', age: 50}, {name: 'moe', age: 40}];</pre>

* _.groupBy(list, iteratee, [context]) : 입력받은 조건으로 조건 결과값을 키로 하여 콜랙션을 반환.

    <pre>
    _.groupBy ([ 'one', 'two', 'three'], 'length');
    => {3 : [ "one", "two"], 5 : [ "three"]}</pre>

* _.indexBy(list, iteratee, [context]) : 입력받은 조건을 index 키로 하여 콜렉션을 반환.

    <pre>
    var stooges = [{name: 'moe', age: 40}, {name: 'larry', age: 50}, {name: 'curly', age: 60}];
    _.indexBy(stooges, 'age');
    => {
        "40": {name: 'moe', age: 40},
        "50": {name: 'larry', age: 50},
        "60": {name: 'curly', age: 60}
       } </pre>

* _.countBy(list, iteratee, [context]) : 해당 그룹의 값의 수에 대한 카운트를 반환.

    <pre>
    _.countBy([1, 2, 3, 4, 5], function(num) {
    return num % 2 == 0 ? 'even': 'odd';
    });
    => {odd: 3, even: 2}</pre>

* _.shuffle(list) : 콜렉션 내 값의 순서를 섞어서 반환.

    <pre>
    _.shuffle([1, 2, 3, 4, 5, 6]);
    => [4, 1, 6, 3, 5, 2] </pre>

* _.sample(list, [n]) : 콜랙션 내에서 원하는 갯수 만큼 랜덤하게 반환.

    <pre>
    _.sample([1, 2, 3, 4, 5, 6], 3);
    => [1, 6, 2]</pre>

* _.toArray(list) : 입력 인자를 배열로 반환하며 arguments 객체를 변환하는 데 유용.

    <pre>
    (function(){ return _.toArray(arguments).slice(1); })(1, 2, 3, 4);
    => [2, 3, 4]</pre>

* _.size(list) : 콜랙션의 수를 반환.

    <pre>
    _.size({one: 1, two: 2, three: 3});
    => 3</pre>

* _.partition(array, predicate) : 하나의 콜랙션을 조건에 따라 분리하여 반환.

    <pre>
    _.partition([0, 1, 2, 3, 4, 5], isOdd);
    => [[1, 3, 5], [0, 2, 4]]</pre>

### Array
배열을 기본인자로 받아들이며 해당 배열을 변환하거나 분석합니다.

* _.first(array, [n]) : 배열의 첫번째 값을 반환합니다.

    <pre>
    _.first([5, 4, 3, 2, 1]);
    => 5</pre>

* _.initial(array, [n]) : 마지막 값을 제외한 나머지를 반환합니다. n을 입력받으면 뒤에서 n개의 값을 제외한 나머지를 반환합니다.

    <pre>
    _.initial([5, 4, 3, 2, 1]);
    => [5, 4, 3, 2]</pre>

* _.last(array, [n]) : 마지막 값을 반환합니다.

    <pre>
    _.last([5, 4, 3, 2, 1]);
    => 1</pre>

* _.rest(array, [index]) : 첫번째 값을 제외한 나머지를 반환합니다. n을 입력받으면 앞에서 n개의 값을 제외한 나머지를 반환합니다.

    <pre>
    _.rest([5, 4, 3, 2, 1]);
    => [4, 3, 2, 1]</pre>

* _.compact(array) : false 값들을 제외한 값들을 반환합니다.

    <pre>
    _.compact([0, 1, false, 2, '', 3]);
    => [1, 2, 3]</pre>

* _.flatten(array, [shallow]) : 배열내의 차원을 제거하여 반환합니다.

    <pre>
    _.flatten([1, [2], [3, [[4]]]]);
    => [1, 2, 3, 4];
 
    _.flatten([1, [2], [3, [[4]]]], true);
    => [1, 2, 3, [[4]]];</pre>

* _.without(array, *values) : 제외할 값들을 인자로 넘겨주어 배열에서 해당 값을 제외한 값들을 반환합니다.

    <pre>
    _.without([1, 2, 1, 0, 3, 1, 4], 0, 1);
    => [2, 3, 4]</pre>

* _.union(*arrays) : 배열들을 합집합화 하여 반환합니다.

    <pre>
    _.union([1, 2, 3], [101, 2, 1, 10], [2, 1]);
    => [1, 2, 3, 101, 10]</pre>

* _.intersection(*arrays) : 배열들을 교집합화 하여 반환합니다.

    <pre>
    _.intersection([1, 2, 3], [101, 2, 1, 10], [2, 1]);
    => [1, 2]</pre>

* _.difference(array, *others) : 배열들을 차집합화 하여 반환합니다.

    <pre>
    _.difference([1, 2, 3, 4, 5], [5, 2, 10]);
    => [1, 3, 4]</pre>

* _.uniq(array, [isSorted], [iteratee]) : 중복값을 제외하여 반환합니다.

    <pre>
    _.uniq([1, 2, 1, 4, 1, 3]);
    => [1, 2, 4, 3]</pre>

* _.zip(*arrays) : 인자로 넘겨받은 배열들을 인덱스가 동일한 값들 끼리 묶어서 반환합니다.

    <pre>
    _.zip(['moe', 'larry', 'curly'], [30, 40, 50], [true, false, false]);
    => [["moe", 30, true], ["larry", 40, false], ["curly", 50, false]]</pre>

* _.unzip(array) : 

    <pre>
    _.unzip([["moe", 30, true], ["larry", 40, false], ["curly", 50, false]]);
    => [['moe', 'larry', 'curly'], [30, 40, 50], [true, false, false]]</pre>

* _.object(list, [values]) : 인자로 넘겨받은 배열들을 합쳐서 key/value를 가지는 객체로 만들어 반환합니다.

    <pre>
    _.object(['moe', 'larry', 'curly'], [30, 40, 50]);
    => {moe: 30, larry: 40, curly: 50}

    _.object([['moe', 30], ['larry', 40], ['curly', 50]]);
    => {moe: 30, larry: 40, curly: 50}</pre>

* _.indexOf(array, value, [isSorted]) : 배열내 해당 값의 첫번째 인덱스를 반환합니다.

    <pre>
    _.indexOf([1, 2, 3], 2);
    => 1</pre>

* _.lastIndexOf(array, value, [fromIndex]) : 배열내 해당 값의 마지막 인덱스를 반환합니다.

    <pre>
    _.lastIndexOf([1, 2, 3, 1, 2, 3], 2);
    => 4</pre>

* _.sortedIndex(list, value, [iteratee], [context]) : 해당 값을 배열에 삽입하여 정렬되었을 때의 인덱스 값을 반환합니다.
    <pre>
    _.sortedIndex([10, 20, 30, 40, 50], 35);
    => 3

    var stooges = [{name: 'moe', age: 40}, {name: 'curly', age: 60}];
    _.sortedIndex(stooges, {name: 'larry', age: 50}, 'age');
    => 1</pre>

* _.findIndex(array, predicate, [context]) : 

    <pre>
    _.findIndex([4, 6, 8, 12], isPrime);
    => -1 // not found
    _.findIndex([4, 6, 7, 12], isPrime);
    => 2</pre>

* _.findLastIndex(array, predicate, [context]) :

    <pre>
    var users = [{'id': 1, 'name': 'Bob', 'last': 'Brown'},
             {'id': 2, 'name': 'Ted', 'last': 'White'},
             {'id': 3, 'name': 'Frank', 'last': 'James'},
             {'id': 4, 'name': 'Ted', 'last': 'Jones'}];
    _.findLastIndex(users, {
      name: 'Ted'
    });
    => 3</pre> 

* _.range([start], stop, [step]) : 인자 범위에 해당하는 값의 배열을 생성하여 반환합니다.

    <pre>
    _.range(10);
    => [0, 1, 2, 3, 4, 5, 6, 7, 8, 9]
    _.range(1, 11);
    => [1, 2, 3, 4, 5, 6, 7, 8, 9, 10]
    _.range(0, 30, 5);
    => [0, 5, 10, 15, 20, 25]
    _.range(0, -10, -1);
    => [0, -1, -2, -3, -4, -5, -6, -7, -8, -9]
    _.range(0);
    => []</pre>

### Function
함수를 확장하거나 호출 시점을 조절합니다.

* _.bind(function, object, *arguments) : 함수에 object 값과 인자를 binding 합니다.

    <pre>
    var func = function(greeting){ return greeting + ': ' + this.name };
    func = _.bind(func, {name: 'moe'}, 'hi');
    func();
    => 'hi: moe'</pre>

* _.bindAll(object, *methodNames) : 입력받은 함수 이름들을 해당 객체에 모두 binding 합니다.

    <pre>
    var buttonView = {
      label  : 'underscore',
      onClick: function(){ alert('clicked: ' + this.label); },
      onHover: function(){ console.log('hovering: ' + this.label); }
    };
    _.bindAll(buttonView, 'onClick', 'onHover');
    // When the button is clicked, this.label will have the correct value.
    jQuery('#underscore_button').on('click', buttonView.onClick);</pre>

* _.partial(function, *arguments) : 기존의 함수에 인자값을 고정하여 새로운 함수를 반환한다.

    <pre>
    var subtract = function(a, b) { return b - a; };
    sub5 = _.partial(subtract, 5);
    sub5(20);
    => 15

    // Using a placeholder
    subFrom20 = _.partial(subtract, _, 20);
    subFrom20(5);
    => 15</pre>

* _.memoize(function, [hashFunction]) : 함수를 caching 함으로써 함수처리 속도를 높일 수 있도록합니다.

    <pre>
    var fibonacci = _.memoize(function(n) {
      return n < 2 ? n: fibonacci(n - 1) + fibonacci(n - 2);
    });</pre>

* _.delay(function, wait, *arguments) : setTimeout 처럼 특정 시간이후에 함수 호출을 합니다.

    <pre>
    var log = _.bind(console.log, console);
    _.delay(log, 1000, 'logged later');
    => 'logged later' // Appears after one second.</pre>

* _.defer(function, *arguments) : 함수가 종료되기 전에 호출되도록 함수 큐에 등록한다.

    <pre>
    _.defer(function(){ alert('deferred'); });
    // Returns from the function before the alert runs.</pre>

* _.throttle(function, wait, [options]) : 특정 delay 안에 반복적으로 호출이 되면 첫 호출만 유요하게 호출하는 함수로 반환한다.

    <pre>
    var throttled = _.throttle(updatePosition, 100);
    $(window).scroll(throttled);</pre>

* _.debounce(function, wait, [immediate]) : 특정 delay 이후에 호출이 되는 함수로 반환한다.

    <pre>
    var lazyLayout = _.debounce(calculateLayout, 300);
    $(window).resize(lazyLayout);</pre>

* _.once(function) : 무조건 한번만 호출이되는 함수로 반환한다.

    <pre>
    var initialize = _.once(createApplication);
    initialize();
    initialize();
    // Application is only created once.</pre>

* _.after(count, function) : 특정 회수의 호출이 이루어져야 유효 호출이되는 함수로 반환한다.

    <pre>
    var renderNotes = _.after(notes.length, render);
    _.each(notes, function(note) {
      note.asyncSave({success: renderNotes});
    });
    // renderNotes is run once, after all notes have saved.</pre>

* _.before(count, function) : 몇회 이상 호출 되지 못하게 하는 함수로 반환한다.

    <pre>
    var monthlyMeeting = _.before(3, askForRaise);
    monthlyMeeting();
    monthlyMeeting();
    monthlyMeeting();
    // the result of any subsequent calls is the same as the second call</pre>

* _.wrap(function, wrapper) : 함수를 wrapping한 함수를 반환한다.

    <pre>
    var hello = function(name) { return "hello: " + name; };
    hello = _.wrap(hello, function(func) {
      return "before, " + func("moe") + ", after";
    });
    hello();
    => 'before, hello: moe, after'</pre>

* _.negate(predicate) : 인자의 부정형을 예측하는 함수를 반환한다.

    <pre>
    var isFalsy = _.negate(Boolean);
    _.find([-2, -1, 0, 1, 2], isFalsy);
    => 0</pre>

* _.compose(*functions) : 입력받은 함수를 조합한 함수를 반환한다.

    <pre>
    var greet    = function(name){ return "hi: " + name; };
    var exclaim  = function(statement){ return statement.toUpperCase() + "!"; };
    var welcome = _.compose(greet, exclaim);
    welcome('moe');
    => 'hi: MOE!'</pre>

### Object
객체를 확장하거나 객체를 분석

* _.keys(object) : 인자 객체의 모든 key들을 반환한다.

    <pre>
    _.keys({one: 1, two: 2, three: 3});
    => ["one", "two", "three"]</pre>

* _.allKeys(object) : 

    <pre>
    function Stooge(name) {
      this.name = name;
    }
    Stooge.prototype.silly = true;
    _.allKeys(new Stooge("Moe"));
    => ["name", "silly"]</pre>

* _.values(object) : 인자 객체의 모든 value들을 반환한다.

    <pre>
    _.values({one: 1, two: 2, three: 3});
    => [1, 2, 3]</pre>

* _.mapObject(object, iteratee, [context]) : 

    <pre>
    _.mapObject({start: 5, end: 12}, function(val, key) {
      return val + 5;
    });
    => {start: 10, end: 17}</pre>

* _.pairs(object) : 인자 객체를 [key,value] 쌍의 리스트로 반환한다.
  
    <pre>
    _.pairs({one: 1, two: 2, three: 3});
    => [["one", 1], ["two", 2], ["three", 3]]</pre>

* _.invert(object) : 인자 객체의 key와 value를 역전시켜 반환한다.

    <pre>
    _.invert({Moe: "Moses", Larry: "Louis", Curly: "Jerome"});
    => {Moses: "Moe", Louis: "Larry", Jerome: "Curly"};</pre>

* _.create(prototype, props) : 

    <pre>
    var moe = _.create(Stooge.prototype, {name: "Moe"});</pre>

* _.functions(object) : 인자 객체가 가진 모든 함수 명을 반환한다.

    <pre>
    _.functions(_);
    => ["all", "any", "bind", "bindAll", "clone", "compact", "compose" ...</pre>

* _.findKey(object, predicate, [context]) : 

* _.extend(destination, *sources) : 객체들을 통합하여 반환한다.

    <pre>
    _.extend({name: 'moe'}, {age: 50});
    => {name: 'moe', age: 50}</pre>

* _.extendOwn(destination, *sources) : 

* _.pick(object, *keys) : 특정 key/value 만을 반환한다.

    <pre>
    _.pick({name: 'moe', age: 50, userid: 'moe1'}, 'name', 'age');
    => {name: 'moe', age: 50}
    _.pick({name: 'moe', age: 50, userid: 'moe1'}, function(value, key, object) {
      return _.isNumber(value);
    });
    => {age: 50}</pre>

* _.omit(object, *keys) : 특정 key/value를 제외한 나머지를 반환한다.

    <pre>
    _.omit({name: 'moe', age: 50, userid: 'moe1'}, 'userid');
    => {name: 'moe', age: 50}
    _.omit({name: 'moe', age: 50, userid: 'moe1'}, function(value, key, object) {
      return _.isNumber(value);
    });
    => {name: 'moe', userid: 'moe1'}</pre>

* _.defaults(object, *defaults) : 객체에 default 값을 설정한다.

    <pre>
    var iceCream = {flavor: "chocolate"};
    _.defaults(iceCream, {flavor: "vanilla", sprinkles: "lots"});
    => {flavor: "chocolate", sprinkles: "lots"}</pre>

* _.clone(object) : 객체를 복사하여 반환한다.

    <pre>
    _.clone({name: 'moe'});
    => {name: 'moe'};</pre>

* _.tap(object, interceptor) : 객체를 인자로 받은 함수에 넘겨주고 객체를 다시 반환한다.

    <pre>
    _.chain([1,2,3,200])
      .filter(function(num) { return num % 2 == 0; })
      .tap(alert)
      .map(function(num) { return num * num })
      .value();
    => // [2, 200] (alerted)
    => [4, 40000]</pre>

* _.has(object, key) : 객체가 해당 key를 가지고 있는지 여부를 반환한다.

    <pre>
    _.has({a: 1, b: 2, c: 3}, "b");
    => true</pre>

* _.property(key) : 인자로 받은 key의 값을 반환하는 함수를 반환한다.

    <pre>
    var stooge = {name: 'moe'};
    'moe' === _.property('name')(stooge);
    => true</pre>

* _.propertyOf(object) : 

    <pre>
    var stooge = {name: 'moe'};
    _.propertyOf(stooge)('name');
    => 'moe'</pre>

* _.matcher(attrs) : 해당 key/value를 포함하는지 판단하는 함수를 반환한다.

    <pre>
    var ready = _.matcher({selected: true, visible: true});
    var readyToGoList = _.filter(list, ready);</pre>

* _.isEqual(object, other) : 객체를 비교하여 동일한지 판단한다.

    <pre>
    var stooge = {name: 'moe', luckyNumbers: [13, 27, 34]};
    var clone  = {name: 'moe', luckyNumbers: [13, 27, 34]};
    stooge == clone;
    => false
    _.isEqual(stooge, clone);
    => true</pre>

* _.isMatch(object, properties) : 

    <pre>
    var stooge = {name: 'moe', age: 32};
    _.isMatch(stooge, {age: 32});
    => true</pre>

* _.isEmpty(object) : 빈객체인지 확인한다.

    <pre>
    _.isEmpty([1, 2, 3]);
    => false
    _.isEmpty({});
    => true</pre>

* _.isElement(object) : DOM 객체인지 확인한다.

    <pre>
    _.isElement(jQuery('body')[0]);
    => true</pre>

* _.isArray(object) : 배열인지 확인한다.

    <pre>
    (function(){ return _.isArray(arguments); })();
    => false
    _.isArray([1,2,3]);
    => true</pre>

* _.isObject(value) : 객체인지 확인한다.

    <pre>
    _.isObject({});
    => true
    _.isObject(1);
    => false</pre>

* _.isArguments(object) : 입력인자인지 확인한다.

    <pre>
    (function(){ return _.isArguments(arguments); })(1, 2, 3);
    => true
    _.isArguments([1,2,3]);
    => false</[pre>

* _.isFunction(object) : 함수인지 확인한다.

    <pre>
    _.isFunction(alert);
    => true</pre>

* _.isString(object) : 문자열인지 확인한다.

    <pre>
    _.isString("moe");
    => true</pre>

* _.isNumber(object) : 숫자인지 확인한다.

    <pre>
    _.isNumber(8.4 * 5);
    => true</pre>

* _.isFinite(object) : 유한 숫자인지 확인한다.

    <pre>
    _.isFinite(-101);
    => true

    _.isFinite(-Infinity);
    => false</pre>

* _.isBoolean(object) : 불리언 값인지 확인한다.

    <pre>
    _.isBoolean(null);
    => false</pre>

* _.isDate(object) : 날짜인지 확인한다.

    <pre>
    _.isDate(new Date());
    => true</pre>

* _.isRegExp(object) : 정규식인지 확인한다.

    <pre>
    _.isRegExp(/moe/);
    => true</pre>

* _.isError(object) : 

    <pre>
    try {
      throw new TypeError("Example");
    } catch (o_O) {
      _.isError(o_O);
    }
    => true</pre>

* _.isNaN(object) : NaN인지 확인한다.

    <pre>
    _.isNaN(NaN);
    => true
    isNaN(undefined);
    => true
    _.isNaN(undefined);
    => false</pre>

* _.isNull(object) : null인지 확인한다.

    <pre>
    _.isNull(null);
    => true
    _.isNull(undefined);
    => false</pre>

* _.isUndefined(value) : undefined인지 확인한다.

    <pre>
    _.isUndefined(window.missingVariable);
    => true</pre>

### Utility
유틸 함수들입니다.

- _.noConflict() : underscore 객체를 반환합니다.

    <pre>
    var underscore = _.noConflict();</pre>

- _.identity(value) : 입력받은 인자를 반환합니다.

    <pre>
    var stooge = {name: 'moe'};
    stooge === _.identity(stooge);
    => true</pre>

- _.constant(value) : 입력받은 인자를 반환하는 함수를 반환합니다.

    <pre>
    var stooge = {name: 'moe'};
    stooge === _.constant(stooge)();
    => true</pre>

- _.noop() : undefined를 반환합니다.
    
    <pre>
    obj.initialize = _.noop;</pre>

- _.times(n, iteratee, [context]) : 입력된 n 번 만큼 함수를 반복합니다. 반복시에 index값을 인자로 받으며 결과값의 배열을 반환합니다.
    
    <pre>
    _(3).times(function(n){ genie.grantWishNumber(n); });</pre>

- _.random(min, max) : 범위내의 random값을 생성합니다.

    <pre>
    _.random(0, 100);
    => 42</pre>

- _.mixin(object) : 객체에 함수를 추가하여 확장합니다.

    <pre>
    _.mixin({
      capitalize: function(string) {
        return string.charAt(0).toUpperCase() + string.substring(1).toLowerCase();
      }
    });
    _("fabio").capitalize();
    => "Fabio"</pre>

- _.iteratee(value, [context]) : 콜랙션에서 각 요소에 대한 값을 처리하는 콜백함수를 반환합니다.

    <pre>
    // No value
    _.iteratee();
    => _.identity()

    // Function
    _.iteratee(function(n) { return n * 2; });
    => function(n) { return n * 2; }

    // Object
    _.iteratee({firstName: 'Chelsea'});
    => _.matcher({firstName: 'Chelsea'});

    // Anything else
    _.iteratee('firstName');
    => _.property('firstName');</pre>

- _.uniqueId([prefix]) : unique ID를 생성합니다. prefix를 받으면 prefix에 ID를 붙여서 반환합니다.

    <pre>
    _.uniqueId('contact_');
    => 'contact_104'</pre>

- _.escape(string) : HTML에 삽입가능한 문자열로 변환하여 반환합니다.

    <pre>
    _.escape('Curly, Larry & Moe');
    => "Curly, Larry &amp; Moe"</pre>

- _.unescape(string) : escape 함수의 반대로 escape 변환된 문자를 재변환하여 반환합니다.

    <pre>
    _.unescape('Curly, Larry &amp; Moe');
    => "Curly, Larry & Moe"</pre>

- _.result(object, property, [defaultValue]) : 인자로 받은 이름을 가진 객체 값이 함수이면 해당 함수를 실행하여 값을 반환한다.

    <pre>
    var object = {cheese: 'crumpets', stuff: function(){ return 'nonsense'; }};
    _.result(object, 'cheese');
    => "crumpets"
    _.result(object, 'stuff');
    => "nonsense"
    _.result(object, 'meat', 'ham');
    => "ham"</pre>

- _.now() : 현재 시간을 정수형 timestamp로 반환한다.

    <pre>
    _.now();
    => 1392066795351</pre>

- _.template(templateString, [settings]) : 탬플릿 포맷이 적용된 함수를 반환한다. <%= %>는 변수나 함수호출, <% %> javascript 코드 호출, <%- %>는 HTML-escape된 문자를 처리한다.

    <pre>
    var compiled = _.template("hello: <%= name %>");
    compiled({name: 'moe'});
    => "hello: moe"

    var template = _.template("<b><%- value %></b>");
    template({value: '<script>'});
    => "<b>&lt;script&gt;</b>"

    var compiled = _.template("<% print('Hello ' + epithet); %>");
    compiled({epithet: "stooge"});
    => "Hello stooge"

    _.templateSettings = {
      interpolate: /\{\{(.+?)\}\}/g
    };

    var template = _.template("Hello {{ name }}!");
    template({name: "Mustache"});
    => "Hello Mustache!"

    _.template("Using 'with': <%= data.answer %>", {variable: 'data'})({answer: 'no'});
    => "Using 'with': no"

    <script>
      JST.project = <%= _.template(jstText).source %>;
    </script></pre>

### Object-Oriented Style

    <pre>
    _.map([1, 2, 3], function(n){ return n * 2; });
    _([1, 2, 3]).map(function(n){ return n * 2; });</pre>

### Chaining
연속적으로 결과를 처리하도록 구조화하는 함수형 프로그래밍 방법을 지원

- _.chain(obj) : value가 호출되기 전까지 계속해서 wrapped 객체를 반환 받도록한다

    <pre>
    var stooges = [{name: 'curly', age: 25}, {name: 'moe', age: 21}, {name: 'larry', age: 23}];
    var youngest = _.chain(stooges)
      .sortBy(function(stooge){ return stooge.age; })
      .map(function(stooge){ return stooge.name + ' is ' + stooge.age; })
      .first()
      .value();
    => "moe is 21"</pre>

- _.chain(obj).value() : wrapped객체의 값을 반환한다.

    <pre>
    _.chain([1, 2, 3]).reverse().value();
    => [3, 2, 1]</pre>


