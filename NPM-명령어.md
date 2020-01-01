# 목차
- [npm](https://github.com/monkeyDugi/monkeyDugiWiki/wiki/NPM-%EB%AA%85%EB%A0%B9%EC%96%B4#npm)
- [node](https://github.com/monkeyDugi/monkeyDugiWiki/wiki/NPM-%EB%AA%85%EB%A0%B9%EC%96%B4#node)
- [babel](https://github.com/monkeyDugi/monkeyDugiWiki/wiki/NPM-%EB%AA%85%EB%A0%B9%EC%96%B4#babel)
## npm
- 모듈 설치<br/>
``npm install <모듈명>``  
- 모듈 제거<br/>
``npm uninstall <모듈명>``  
- js 파일  실행<br/>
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

## node
- 전역 모듈 경로 확인<br/>
``node <파일명>``

## babel
- babel 실행<br/>
``babel <파일명> --presets=es2015``  
- babel 실행 후 파일로 저장하기<br/>
``babel <파일명> --presets=es2015 -o <파일명.out.js>``
