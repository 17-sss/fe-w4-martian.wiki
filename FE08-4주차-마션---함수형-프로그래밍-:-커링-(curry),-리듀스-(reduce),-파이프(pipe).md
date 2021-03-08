## 함수형 프로그래밍 : 커링 (curry), 리듀스 (reduce), 파이프(pipe)

### **1**. _curry, _curryr
함수와 인자를 다루는 기법, 함수에 인자를 하나씩 적용해나가다가 필요한 인자가 모두 채워지면 함수 본체를 실행하는 기법

**1)** _curry   
예시 (1)
```js
function _curry(fn) {
    return function(a) {
        return function(b) {
            return fn(a,b);
        }
    }
}

const add = _curry(function(a, b) {
    return a+b;
});

const add10 = add(10);
const add5 = add(5);
console.log( add10(5) );
console.log( add(5)(3) );
console.log( add5(3) );
console.log( add(10)(3) );
```
- 여기서 `_curry` 함수는 처음에 `fn`이라는 함수를 전달 받는다.  
    - `add` 함수를 보면 알 수 있다.   
        `add`를 선언할 때 만들어 놓은 `_curry`를 사용하는데 `_curry`의 전달인자로 함수를 받는다.   
    - 아래 `add10` & `add5` 변수 같은 경우는 `add` 함수를 사용하여 생성하는데           
        이미 `add` 함수는 `_curry`의 fn을 가지고 있음은 물론 `function(a)~` 를 리턴한 상태이다.   
        _fn이 있고, a 매개변수를 입력받을 차례_

        `add10`을 선언할 때 `add(10)`을 대입해주는데  여기서 `add(10)`은 `function(b)~`를 리턴한 상태.   
        _fn이 있고, a 매개변수가 입력되어 있고, b 매개변수를 입력받을 차례_

        이렇게 만들어진 `add10`함수에 인자를 넣어주면? (여기선 숫자 5를 넣음)    
        `_curry`의 fn 함수가 **실행**된다!

예시 (2)   
```js
function _curry(fn) {
    return function(a, b) {
        return (arguments.length === 2) ? fn(a, b) : function(b) { return fn(a,b) };        
    }
}
const add = _curry(function(a, b) {
    return a+b;
});

console.log( add (1, 2) );
```
- 이 예시의 경우, 처음에 입력받는 매개변수가 1개가 아닌 2개라면 처리하는 방법을 써놓은 것.

    
**2)** _curryr (curry right)   
예시
```js
function _curryr(fn) {
    return function(a, b) {
        return arguments.length === 2 ? fn(a,b) : function(b) { return fn(b, a) };
    }
}

const sub = _curryr((a,b) => a-b);

console.log( sub(10, 5) );  // 5
const sub10 = sub(10);
console.log(sub10(5));  // -5
```
- `curryr`의 경우, 순서만 바뀐 것. 보통은 받은 순서 (왼쪽부터) 순차적으로 받지만   
    이 함수의 경우 오른쪽부터 받음.   
    하지만 한번에 `sub(10, 5)`처럼 매개변수 2개를 입력한다면?   
    curry처럼 왼쪽부터 입력되고 fn(a,b) 함수 실행

### **2**. _get
예시
```js
const _get = _curryr(function(obj, key) {
  return obj == null ? undefined : obj[key];
});

const object = {name: '행복했던 나이', age: 25};
```
- `get`의 경우 객체에 어떤 값을 불러올 때 객체를 한번 더 확인하고 출력하기 위함.   
    보통 없는 값을 입력하여 실행하면 에러가 나니까..

<br/>

### **2**. reduce
**1)** _reduce   
reduce는 축약하는 함수.   
대부분의 경우 원래 들어온 자료와 다른 축약된 자료를 만들기 위해 사용.   
filter나 map은 Array로 들어온 것을 Array로 리턴하지만,   
reduce는 다른 자료를 만들 수 있게 하기 위함.    
(아래 예시와 글을 보면 더 명확)   
   
예시
```js
// Array의 slice를 불러옴. (prototype)
const slice = Array.prototype.slice;

function _rest(list, num) {
    // 위에서 정의해준 slice를 실행. 뒤에 .call을 붙여줘야함
    
    // 여기선 slice.call(기준이 되는 개체 (this), sliceLength);
    return slice.call(list, num || 1);
}
``` 
`_reduce` 함수를 정의하기 전 _rest 유틸함수 생성.
```js
function _reduce(list, iter, memo) {
    // memo가 없을 경우를 대비
    if (arguments.length === 2) {
        memo = list[0];
        // [1] 여기선 slice할 떄 기존 list가 무조건 Array여야하는데.. 이러면 좀 아쉽지?
        // list = list.slice(1);    // 그래서 선언 해놓은 _rest함수를 통해 해결

        // [2] _rest 함수 사용
        list = _rest(list);
    }
    // ----

    _each(list, function(val) {
        memo = iter(memo, val);
    });  
    return memo;
};

// 이 add는 꼭 위에 했던 curry의 add 같음 (맞는 듯)
console.log(
    _reduce([1, 2, 3, 4], add, 0)
);  // 10

console.log(
    _reduce([1, 2, 3, 4], add, 10)
);  // 6


```
- reduce는   
    1번째 매개변수인 (`list`) 자료구조를 기준으로 모든 데이터들을   
    2번째 매개변수에 (`iter`) 들어가는 함수를 통해 축약시켜서 어떠한 새로운 결과를 만들때 사용하는 함수.
- Prototype 관련 참고 (`_rest` 함수)   
    <img src="https://user-images.githubusercontent.com/33610315/110209205-7e2a5b80-7ece-11eb-8bea-ebd66d206695.png" width=400/>   

<br/>

### **3**. pipe
pipe는?   
- 함수들을 인자로 받아서 이 함수를 연속적으로 실행해주는 함수.   
- 들어온 함수들을 앞으로 연속실행 할 준비가 된 함수를 리턴하는 함수.

**1)** pipe라인 만들기   
예시 (1)   
```js
function _pipe() {
    let fns = arguments;
    return function(arg) {
        return _reduce(fns, function(arg, fn) {
            return fn(arg);
        }, arg);
    }
}

let f1 = _pipe(
    function(a) { return a + 1; }, // 1 + 1
    function(a) { return a * 2; }, // 2 * 2
    function(a) { return a * a; }, // 4 * 4
);

console.log(f1(1))
```
- `pipe`는 결국은 `reduce`.   
    - `pipe`의 보다 추상화된 버전이 `reduce`.   
    - `pipe`는 `reduce` 좀 더 특화시켜진 특화 함수   
        보다 추상화된 레벨의 함수가 `reduce`   
- pipe는 reduce로 축약을 하는데 함수들이라는 배열을 통해서 인자들을   
    연속적으로 적용한 최종 결과로 축약하는 그런 함수.
- 함수를 리턴하는 함수.

**2)** _go  
go는?   
- pipe 함수이나 즉시 실행되는 pipe 함수.   
```js
function _go(arg) {
    const fns = _rest(arguments);
    return _pipe(null, fns)(arg);
}

let f1 = _go( 1, 
    function(a) { return a + 1; }, // 1 + 1
    function(a) { return a * 2; }, // 2 * 2
    function(a) { return a * a; }, // 4 * 4
    console.log
);

// _go에 map, filter 사용
const users = [
    { age: 20, name: '1'},
    { age: 31, name: '2'},
    { age: 44, name: '3'},
    { age: 21, name: '4'}, 
];
_go(
    users,
    _filter(function (user) {
        return user.age >= 30;
    }),
    _map(_get('name')),
    console.log,
);

_go(
    users,
    _filter((user) => user.age < 30),
    _map(_get('age')),
    console.log,
);
```

<hr/>

### **참고 자료**
- [인프런 (유인동) - curry](https://www.inflearn.com/course/함수형-프로그래밍/lecture/6779?tab=curriculum&speed=1)
- [인프런 (유인동) - reduce](https://www.inflearn.com/course/함수형-프로그래밍/lecture/6780?tab=curriculum&speed=1)
- [인프런 (유인동) - 파이프라인, _go, _pipe, 화살표 함수](https://www.inflearn.com/course/함수형-프로그래밍/lecture/6781?tab=note&speed=1)

