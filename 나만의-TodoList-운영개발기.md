# 목차
[참고](https://firebase.google.com/docs/cli?hl=ko#install-cli-windows)
- [firebase 적용하기]()

# firebase 적용하기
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

<br/>

- 사용할 프로젝트 선택

<br/>

- firebase룰을 설정하기 위한 파일을 만들꺼냐고 물어본다. 일단 만들어보자. (나중에 콘솔 웹에서 설정디 된다고한다)

<br/>

- 호스팅 셋팅 부분으로 public을 입력하고, 기본 url을 index.html로 하겠냐는 물음에 "y"를 선택

<# 목차
[참고](https://firebase.google.com/docs/cli?hl=ko#install-cli-windows)
- [firebase 적용하기]()

# firebase 적용하기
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

<br/>

- 사용할 프로젝트 선택

<br/>

- firebase룰을 설정하기 위한 파일을 만들꺼냐고 물어본다. 일단 만들어보자. (나중에 콘솔 웹에서 설정디 된다고한다)

<br/>

- 호스팅 셋팅 부분으로 public을 입력하고, 기본 url을 index.html로 하겠냐는 물음에 "y"를 선택

<br/>

- firebase 웹 서버 실행을 하면 5000포트로 public에 있는 index.html을 실행한다.



