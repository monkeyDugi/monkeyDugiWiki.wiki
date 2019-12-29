# 목차
- [callback 지옥을 탈출하기 위한 promise](https://github.com/monkeyDugi/monkeyDugiWiki/wiki/callback-%EC%A7%80%EC%98%A5%EA%B3%BC-promise#callback-%EC%A7%80%EC%98%A5%EC%9D%84-%ED%83%88%EC%B6%9C%ED%95%98%EA%B8%B0-%EC%9C%84%ED%95%9C-promise)  
  - [sec초 마다 현재 시간을 리턴 해주는 함수를 만든다](https://github.com/monkeyDugi/monkeyDugiWiki/wiki/callback-%EC%A7%80%EC%98%A5%EA%B3%BC-promise#sec%EC%B4%88-%EB%A7%88%EB%8B%A4-%ED%98%84%EC%9E%AC-%EC%8B%9C%EA%B0%84%EC%9D%84-%EB%A6%AC%ED%84%B4-%ED%95%B4%EC%A3%BC%EB%8A%94-%ED%95%A8%EC%88%98%EB%A5%BC-%EB%A7%8C%EB%93%A0%EB%8B%A4)  
  - [1초 마다 현재 시간을 출력하는 callback 함수를 만들어 보자](https://github.com/monkeyDugi/monkeyDugiWiki/wiki/callback-%EC%A7%80%EC%98%A5%EA%B3%BC-promise#1%EC%B4%88-%EB%A7%88%EB%8B%A4-%ED%98%84%EC%9E%AC-%EC%8B%9C%EA%B0%84%EC%9D%84-%EC%B6%9C%EB%A0%A5%ED%95%98%EB%8A%94-callback-%ED%95%A8%EC%88%98%EB%A5%BC-%EB%A7%8C%EB%93%A4%EC%96%B4-%EB%B3%B4%EC%9E%90)  
  - [그렇다면 어떻게 해야 1초 마다 callback을 할 수 있을까?](https://github.com/monkeyDugi/monkeyDugiWiki/wiki/callback-%EC%A7%80%EC%98%A5%EA%B3%BC-promise#%EA%B7%B8%EB%A0%87%EB%8B%A4%EB%A9%B4-%EC%96%B4%EB%96%BB%EA%B2%8C-%ED%95%B4%EC%95%BC-1%EC%B4%88-%EB%A7%88%EB%8B%A4-callback%EC%9D%84-%ED%95%A0-%EC%88%98-%EC%9E%88%EC%9D%84%EA%B9%8C)  
  - [promise를 사용하여 가독성이 좋은 코드를 만들어 보자.](https://github.com/monkeyDugi/monkeyDugiWiki/wiki/callback-%EC%A7%80%EC%98%A5%EA%B3%BC-promise#promise%EB%A5%BC-%EC%82%AC%EC%9A%A9%ED%95%98%EC%97%AC-%EA%B0%80%EB%8F%85%EC%84%B1%EC%9D%B4-%EC%A2%8B%EC%9D%80-%EC%BD%94%EB%93%9C%EB%A5%BC-%EB%A7%8C%EB%93%A4%EC%96%B4-%EB%B3%B4%EC%9E%90)
#
# callback 지옥을 탈출하기 위한 promise
callback을 매개변수로 받는 외부API 중 setTimeout()이라는 함수는 비동기 함수이다.  
stack영역에서 바로 실행되는 것이 아닌 **외부에서 실행을 한 후 stack Q영역**에서 대기를 한다.  
그렇기 때문에 문제가 발생한다. 밑에서 예를 들어보자  

### sec초 마다 현재 시간을 리턴 해주는 함수를 만든다  
```javascript
function delay (sec, callback) {  
  setTimeout(() => {  
    callback(new Date().toISOString())  
  }, sec * 1000)  
}
```
<br/>

### 1초 마다 현재 시간을 출력하는 callback 함수를 만들어 보자
```javascript
delay(1, (result) => {
  console.log(1, result)
})

delay(1, (result) => {
  console.log(2, result)
})

delay(1, (result) => {
  console.log(3, result)
})

// 출력 
// 1 '2019-12-29T12:40:14.095Z'
// 2 '2019-12-29T12:40:14.100Z'
// 3 '2019-12-29T12:40:14.153Z' 
```
하지만 예상과는 다르게 모두 동일한 시간이 출력된다.  
분명히 1초마다 현재 시간을 출력하는 함수를 실행 했는데 어떻게 이럴까?
이유는 callstack영역에서 setTimeout함수가 바로 실행되는 것이 아니기 때문이다.  
setTimeout함수는 외부API로써 브라우저에서 비동기적으로 실행이 되며, 실행이 완료되면 stack Q 영역에서 대기를 한다.  
event loop가 계속 callstack 영역과 stack Q 영역을 확인하고, callstack영역이 완전히 비어있으면 그 때 stack Q 영역에서 
callstack 영역으로 넣어 실행하게 된다.  

결과적으로,  
첫 번째 delay함수가 callstack영역에 선언되어, webAPI에서 setTimeout을 실행한다. 이때 callstack 영역에서  
첫 번째 delay함수는 제거되고, 두 번째 delay함수가 선언되고, setTimeout함수는 stack Q영역에서 callstack 영역이 텅텅  
빌 때 까지 대기를 한다.  
결국, 두 번째와 세 번째도 동일하게 진행되고, stack Q영역에 setTimeout함수가 3개 쌓이게 되며, 
이제서야 callback함수를 하나 씩 실행하게 되므로, 거의 동시적으로 작업이 이루어지는 것 처럼 빠르게 진행된다.  
<br/>
### 그렇다면 어떻게 해야 1초 마다 callback을 할 수 있을까?
```javascript
delay(1, (result) => {
  console.log(1, result)

  delay(1, (result) => {
    //console.log(2, result)  그나마 알아보기 쉬운 코드

    delay(1, (result) => {
      console.log(3, result)
    })
   console.log(2, result) // 훨씬 알아보기 어려운 코드
  })
})
```
위와 같이 callback 안에 callback 안에 callback을 하면 해결이 된다. callback 완료 후 다음 delay함수를 호출하기 때문이다.  
하지만 로직이 복잡해 질수록 가독성이 떨어지게 된다.  
주석으로 표시한 **훨씬 알아보기 어려운 코드**처럼 작성하여도 동일한 동작을 하기 때문에 더욱 더 가독성이 떨어지는 상황도
발생할 수 있다.
그래서 promise가 등장한다.  
<br/>
### promise를 사용하여 가독성이 좋은 코드를 만들어 보자.
```javascript
function delayP (sec) {
  return new Promise((resolve, reject) => {
    setTimeout(() => {
      resolve(new Date().toISOString())
    }, sec * 1000)
  })
}

// then사용
delayP(1).then((result) => {
  console.log(1, result)
  return delayP(1)
}).then((result) => {
  console.log(2, result)
  return delayP(1)
}).then((result) => {
  console.log(3, result)
})

// async/await 사용
async function delayAsync () {
  const a = await delayP(1)
  console.log(1, a)
  const b = await delayP(1)
  console.log(2, b)
  const c = await delayP(1)
  console.log(3, c)
}
delayAsync();
```
- resolve : 동작 완료되었 을 때 실행된다.
- reject  : 동작 실패 하였을 때  
- then : resolve가 callback 함수를 실행한다.  
- await : promise완료를 기다린다
- async : 비동기 표현(필수로 써야 await 사용 가능)

- 위와 같은 내용을 보면 알겠지만, 결국 동작이 완료된 후 callback 함수를 실행하고
- console.log찍고
- 다시 delayP함수를 호출하는 방식인 것 이다.

# 참고
- [call stack 개념](https://new93helloworld.tistory.com/358)
- [call stack 동작 방식](https://new93helloworld.tistory.com/361)
- [setTimer 개념](https://www.youtube.com/watch?v=iNH4UQxZexs&list=PLuBMRNcyzsWxcnDdAmJWyWYXuExyP9aS1&index=4)
- [callback과 동기, 비동기](https://www.youtube.com/watch?v=j0Viy3v97gY&list=PLuBMRNcyzsWxcnDdAmJWyWYXuExyP9aS1&index=3)
- [callback 지옥과 promise](https://www.youtube.com/watch?v=CA5EDD4Hjz4&list=PLuBMRNcyzsWxcnDdAmJWyWYXuExyP9aS1)