# 목차
- [npm](https://github.com/monkeyDugi/monkeyDugiWiki/wiki/NPM-%EB%AA%85%EB%A0%B9%EC%96%B4#npm)
- [node](https://github.com/monkeyDugi/monkeyDugiWiki/wiki/NPM-%EB%AA%85%EB%A0%B9%EC%96%B4#node)
- [babel](https://github.com/monkeyDugi/monkeyDugiWiki/wiki/NPM-%EB%AA%85%EB%A0%B9%EC%96%B4#babel)
- [create-react-app](https://github.com/monkeyDugi/monkeyDugiWiki/wiki/NPM-%EB%AA%85%EB%A0%B9%EC%96%B4#create-react-app)
- [webpack](https://github.com/monkeyDugi/monkeyDugiWiki/wiki/NPM-%EB%AA%85%EB%A0%B9%EC%96%B4#webpack)
## npm
- 모듈 설치<br/>
``npm install <모듈명>``  
- 모듈 제거<br/>
``npm uninstall <모듈명>``  
- 전역 모듈 경로 확인<br/>
``npm root -g``  
- 프로젝트 생성(maven과 같은 관리도구), package.json생김<br/>
``npm init``  
- package.json에 디펜던시 추가<br/>
``npm install <모듈명> --save``  
- package.json에 script에 추가된 스크립트를 실행함<br/>
``npm run(생략가능) <스크립트명>``  
- js표준규약
  1. 프로젝트에만 설치<br/>
``npm install standard --save-dev``  
  2. 전역에 설치<br/>
``npm install stadard --global``  
  3. 검출<br/>
``standard``  
  4. 자동 변경<br/>
``standard --fix``  
- 바벨 설치<br/>
``npm install babel-cli babel-preset-es2015 --save``
- 리액트 환경 구축(기본적인 환경을 다 설치해줄 수 있는 자동 빌드 도구<br/>
``npm install -g create-react-app``
- 웹 서버 설치<br/>
``npm install -g serve``
- 웹팩 설치<br/>
``npm install -g webpack``

## node
- js 파일  실행<br/>
``node <파일명>``

## babel
### 최신 자바스크립트 문법을 브라우저가 인식하게 구형 자바스크립트 문법으로 바꿔줌
- babel 실행<br/>
``babel <파일명> --presets=es2015``  
- babel 실행 후 파일로 저장하기<br/>
``babel <파일명> --presets=es2015 -o <파일명.out.js>``
- 저장 시 마다 자동으로 변환해주는 기능<br/>
``babel <파일명> -w -o <파일명.out.js>``
- babel 전용 설정파일 만들어서 편하게 사용하기<br/>
1.
```
$ npm install --save-dev babel-cli
$ npm install --save-dev babel-preset-es2015
```
2. .babelrc라는 파일을 만들어 아래 내용 작성
```
{ "presets": ["es2015"] }
```
3. dest라는 디렉토리를 만들고 src폴더의 파일을 일괄처리
```
$ babel src -d dest
```

## create-react-app
### 리액트 프로젝트의 대부분의 기본적인 것들을 설치 해준다.
- 리액트 프로젝트 생성(자동으로 필요한 모듈들 다 설치됨)<br/>
``create-react-app <디렉토리명>``
- 기본 리액트 서버 실행<br/>
``npm start``
- 빌드(웹에 공개할 전용파일 생성)<br/>
``npm run build``
- 서버 실행(s => build 디렉토리를 서버의 root 디렉토리로 사용하고 싶을 때)<br/>
``serve -s build``

## webpack
- import한 파일을 웹팩을 사용하여 하나로 합쳐 babel처럼 사용한다.<br/>
``webpack <파일명>``