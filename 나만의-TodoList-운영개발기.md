# 목차
- ### 참고
  - [공식문서](https://firebase.google.com/docs/cli?hl=ko#install-cli-windows)
  - [블로그](https://m.blog.naver.com/varkiry05/221202998292)

- ### [firebase 적용하기](https://github.com/monkeyDugi/monkeyDugiWiki/wiki/%EB%82%98%EB%A7%8C%EC%9D%98-TodoList-%EC%9A%B4%EC%98%81%EA%B0%9C%EB%B0%9C%EA%B8%B0#firebase-%EC%A0%81%EC%9A%A9%ED%95%98%EA%B8%B0-1)
  - [firebase 설치 및 웹 서버 구축](https://github.com/monkeyDugi/monkeyDugiWiki/wiki/%EB%82%98%EB%A7%8C%EC%9D%98-TodoList-%EC%9A%B4%EC%98%81%EA%B0%9C%EB%B0%9C%EA%B8%B0#firebase-%EC%84%A4%EC%B9%98-%EB%B0%8F-%EC%9B%B9-%EC%84%9C%EB%B2%84-%EA%B5%AC%EC%B6%95)
  - [firebase 데이터 베이스 구축](https://github.com/monkeyDugi/monkeyDugiWiki/wiki/%EB%82%98%EB%A7%8C%EC%9D%98-TodoList-%EC%9A%B4%EC%98%81%EA%B0%9C%EB%B0%9C%EA%B8%B0#firebase-%EB%8D%B0%EC%9D%B4%ED%84%B0-%EB%B2%A0%EC%9D%B4%EC%8A%A4-%EA%B5%AC%EC%B6%95)
  - [firebase 배포하기](https://github.com/monkeyDugi/monkeyDugiWiki/wiki/%EB%82%98%EB%A7%8C%EC%9D%98-TodoList-%EC%9A%B4%EC%98%81%EA%B0%9C%EB%B0%9C%EA%B8%B0#firebase-%EB%B0%B0%ED%8F%AC%ED%95%98%EA%B8%B0-1)
  - [후기](https://github.com/monkeyDugi/monkeyDugiWiki/wiki/%EB%82%98%EB%A7%8C%EC%9D%98-TodoList-%EC%9A%B4%EC%98%81%EA%B0%9C%EB%B0%9C%EA%B8%B0#firebase-%EB%B0%B0%ED%8F%AC%ED%95%98%EA%B8%B0-1)
#

# firebase 적용하기
### firebase 설치 및 웹 서버 구축
- 1. [회원가입](https://firebase.google.com/) 후 프로젝트를 생성한다.
,이런 모습으로 생성이 된다.
<div>
<img src="https://user-images.githubusercontent.com/53487385/71821713-2fb8db80-30d6-11ea-9021-3cea0167862f.PNG"/>
</div>  

<br/>

- 2. 개발용 로컬 웹서버 구축하기
```
$ npm install -g firebase-tools
$ firebase login => firebase에 로그인
$ firebase list => 제대로 설치 되었는지 내가 만든 firebase 프로젝트를 확인한다
$ firebase init => firebase 프로젝트 초기화
```

<br/>

- 스페이스로 선택을 하며, Database, Hosting만 사용할 목적이므로 선택한다.
![1](https://user-images.githubusercontent.com/53487385/71823729-5299be80-30db-11ea-8ff1-3479fc29d835.PNG)

<br/>

- 아까 만들어놓은 프로젝트가 있기 때문에 "Use an existing project"를 선택
![2](https://user-images.githubusercontent.com/53487385/71825123-83c7be00-30de-11ea-957f-d369fabd3904.PNG)

<br/>

- 사용할 프로젝트 선택  
![3](https://user-images.githubusercontent.com/53487385/71825155-93df9d80-30de-11ea-8aaa-9a1cf29cac3f.PNG)

<br/>

- firebase룰을 설정하기 위한 파일을 만들꺼냐고 물어본다. 일단 만들어보자.(나중에 콘솔 웹에서 설정디 된다고한다)

![4](https://user-images.githubusercontent.com/53487385/71825201-a954c780-30de-11ea-85a7-4d34a82f8a8d.PNG)

<br/>

- 호스팅 셋팅 부분으로 public을 입력하고, 기본 url을 index.html로 하겠냐는 물음에 "y"를 선택
![5](https://user-images.githubusercontent.com/53487385/71825232-c25d7880-30de-11ea-9fbd-97cfa5e0d497.PNG)

<br/>

- firebase 웹 서버 실행을 하면 5000포트로 public에 있는 index.html을 실행한다.
```
$ firebase serve
```

<br/>

### firebase 데이터 베이스 구축
- [공식문서 참고](https://firebase.google.com/docs/database/web/start)
- firebase의 데이터 베이스느는 관계형 데이터 베이스가 아니라 JSON으로 관리가 된다.
<br/>

1. 권한 인증을 하지 않을 것 이므로 daatabase.rule.json에서 권한을 모두로 설정한다.
```javascript
{
  "rules": {
    ".read": true,
    ".write": true
  }
}
```

<br/>

2. 먼저 firebase 콘솔로 접속해서 웹앱을 추가하고 Firebase SDK snippet의 코드를 그대로 복사해서 소스에 넣는다.
   - 밑에 "본인" 정보들은 웹앱 추가하면 다 보여줄 거임. 콘솔에도 다 있음
```javascript
    // head 태그에 추가
    <script src="https://www.gstatic.com/firebasejs/7.6.1/firebase.js"></script>
      // body 태그 최하단에 추가
      // Your web app's Firebase configuration
      var firebaseConfig = {
        apiKey: "본인 apikey",
        authDomain: "본인 projectId.firebaseapp.com",
        databaseURL: "https://본인 projectId.firebaseio.com",
        projectId: "본인 projectId",
        storageBucket: "본인 projectId.appspot.com",
        messagingSenderId: "본인 senderId",
        appId: "본인 appId",
        measurementId: "본인Id"
      };
      // Initialize Firebase
      firebase.initializeApp(firebaseConfig);
```

<br/>

3. 데이터 쓰기
```javascript
      // 매번 데이터를 최신으로 초기화 한다.
      database.ref('test/').set({"name": "테스트2", "intro": "인삿말"})
      database.ref('test/').set({"name": "테스트1", "intro": "인삿말1"})
      // 매번 고유 키를 생성하여 그 밑에 데이터를 넣는다.
      database.ref('test/').push({"name": "테스트2", "intro": "인삿말"})
      database.ref('test/').push({"name": "테스트3", "거주지": "방화"})
```

<br/>

4. 데이터 읽기
```javascript
      // 데이터 읽기
      dataTestRef = database.ref('test/')
      dataTestRef.on('child_added', function (data) {
        console.log(data.val())
      })
```

<br/>

5. 데이터 수정
- 해당 키값으로 수정을 한다.
```javascript
      // 데이터 수정
      // push로 생성했을 때 생긴 key값을 가져와서 수정
      dataTestRef = database.ref('test/')
      dataTestRef.on('child_added', function (data) {
        console.log(data.val(), 'key: ', data.key)
      })
      
      dataTestRef = database.ref('test/-Ly4P4C_QVovB2-0Wc-7').update({
        거주지: '가양2동'
      })
```

<br/>

6. 데이터 삭제
- 위의 수정과 같이 키값을 가지고 삭제한다.
```javascript
      // 수정과 같이 키값을 가지고 삭제한다.
      dataTestRef = database.ref('test/-Ly4P4C_QVovB2-0Wc-7').remove()
```

<br/>

### firebase 배포하기
- firebase 콘솔에 들어가서 Hosting 부분을 보면 도메인과 사용량 확인이 가능하다
```
$ firebase deploy
```

<br/>

### 후기
- 일단 연동만 했지만 확실히 서버언어가 필요없고, 항상 스프링, 스프링부트를 이용해서 
  tomcat으로 서버를 띄우고, ec2로 호스팅을 했었는데 이러한 과정을 생략할 수 있어서 편할 것 같다.
  하지만 JSON 구조이고, 관계형이 아니라는 점에서 규모가 커지면 어떻게 사용할까 의문이 든다. 아직 제대로 제대로
  사용해보지 않아서 모르겠지만..