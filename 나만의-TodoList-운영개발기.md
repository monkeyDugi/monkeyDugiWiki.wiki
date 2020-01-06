# 목차
- ### 참고
  - [공식문서](https://firebase.google.com/docs/cli?hl=ko#install-cli-windows)
  - [블로그](https://m.blog.naver.com/varkiry05/221202998292)

- ### [firebase 적용하기](https://github.com/monkeyDugi/monkeyDugiWiki/wiki/%EB%82%98%EB%A7%8C%EC%9D%98-TodoList-%EC%9A%B4%EC%98%81%EA%B0%9C%EB%B0%9C%EA%B8%B0#firebase-%EC%A0%81%EC%9A%A9%ED%95%98%EA%B8%B0-1)
  - [firebase 설치 및 웹 서버 구축](https://github.com/monkeyDugi/monkeyDugiWiki/wiki/%EB%82%98%EB%A7%8C%EC%9D%98-TodoList-%EC%9A%B4%EC%98%81%EA%B0%9C%EB%B0%9C%EA%B8%B0#firebase-%EC%84%A4%EC%B9%98-%EB%B0%8F-%EC%9B%B9-%EC%84%9C%EB%B2%84-%EA%B5%AC%EC%B6%95)
  - [firebase 데이터 베이스 구축](https://github.com/monkeyDugi/monkeyDugiWiki/wiki/%EB%82%98%EB%A7%8C%EC%9D%98-TodoList-%EC%9A%B4%EC%98%81%EA%B0%9C%EB%B0%9C%EA%B8%B0#firebase-%EB%8D%B0%EC%9D%B4%ED%84%B0-%EB%B2%A0%EC%9D%B4%EC%8A%A4-%EA%B5%AC%EC%B6%95)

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

- firebase룰을 설정하기 위한 파일을 만들꺼냐고 물어본다. 일단 만들어보자. (나중에 콘솔 웹에서 설정디 된다고한다)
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
- firebase의 데이터 베이스느는 관계형 데이터 베이스가 아니라 JSON으로 관리가 된다.


