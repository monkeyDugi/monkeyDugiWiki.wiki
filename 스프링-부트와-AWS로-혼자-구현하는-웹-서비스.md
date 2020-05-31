# 스프링부트 + JPA + AWS 기초
# 버전
- SpringBoot : 2.7.1.RELEASE
- lombok : 1.18.8
- gradle : 4.10.2
- Junit : 4.12

# 정리
### - [에러](https://github.com/monkeyDugi/monkeyDugiWiki/wiki/%EC%8A%A4%ED%94%84%EB%A7%81-%EB%B6%80%ED%8A%B8%EC%99%80-AWS%EB%A1%9C-%ED%98%BC%EC%9E%90-%EA%B5%AC%ED%98%84%ED%95%98%EB%8A%94-%EC%9B%B9-%EC%84%9C%EB%B9%84%EC%8A%A4#%EC%97%90%EB%9F%AC)
- [@RequiredArgsConstructor 에러](https://github.com/monkeyDugi/monkeyDugiWiki/wiki/%EC%8A%A4%ED%94%84%EB%A7%81-%EB%B6%80%ED%8A%B8%EC%99%80-AWS%EB%A1%9C-%ED%98%BC%EC%9E%90-%EA%B5%AC%ED%98%84%ED%95%98%EB%8A%94-%EC%9B%B9-%EC%84%9C%EB%B9%84%EC%8A%A4#--requiredargsconstructor-%EC%97%90%EB%9F%AC)

### - [setter는 지양한다](https://github.com/monkeyDugi/monkeyDugiWiki/wiki/%EC%8A%A4%ED%94%84%EB%A7%81-%EB%B6%80%ED%8A%B8%EC%99%80-AWS%EB%A1%9C-%ED%98%BC%EC%9E%90-%EA%B5%AC%ED%98%84%ED%95%98%EB%8A%94-%EC%9B%B9-%EC%84%9C%EB%B9%84%EC%8A%A4#setter%EB%8A%94-%EC%A7%80%EC%96%91%ED%95%9C%EB%8B%A4)
### - [생성자 보다 Builder를 지향한다](https://github.com/monkeyDugi/monkeyDugiWiki/wiki/%EC%8A%A4%ED%94%84%EB%A7%81-%EB%B6%80%ED%8A%B8%EC%99%80-AWS%EB%A1%9C-%ED%98%BC%EC%9E%90-%EA%B5%AC%ED%98%84%ED%95%98%EB%8A%94-%EC%9B%B9-%EC%84%9C%EB%B9%84%EC%8A%A4#%EC%83%9D%EC%84%B1%EC%9E%90-%EB%B3%B4%EB%8B%A4-builder%EB%A5%BC-%EC%A7%80%ED%96%A5%ED%95%9C%EB%8B%A4)

### - [domain패키지](https://github.com/monkeyDugi/monkeyDugiWiki/wiki/%EC%8A%A4%ED%94%84%EB%A7%81-%EB%B6%80%ED%8A%B8%EC%99%80-AWS%EB%A1%9C-%ED%98%BC%EC%9E%90-%EA%B5%AC%ED%98%84%ED%95%98%EB%8A%94-%EC%9B%B9-%EC%84%9C%EB%B9%84%EC%8A%A4#domain-%ED%8C%A8%ED%82%A4%EC%A7%80)
### - [application.properties](https://github.com/monkeyDugi/monkeyDugiWiki/wiki/%EC%8A%A4%ED%94%84%EB%A7%81-%EB%B6%80%ED%8A%B8%EC%99%80-AWS%EB%A1%9C-%ED%98%BC%EC%9E%90-%EA%B5%AC%ED%98%84%ED%95%98%EB%8A%94-%EC%9B%B9-%EC%84%9C%EB%B9%84%EC%8A%A4#applicationproperties-%EC%84%A4%EC%A0%95)
- [쿼리로그 보기 설정](https://github.com/monkeyDugi/monkeyDugiWiki/wiki/%EC%8A%A4%ED%94%84%EB%A7%81-%EB%B6%80%ED%8A%B8%EC%99%80-AWS%EB%A1%9C-%ED%98%BC%EC%9E%90-%EA%B5%AC%ED%98%84%ED%95%98%EB%8A%94-%EC%9B%B9-%EC%84%9C%EB%B9%84%EC%8A%A4#--%EC%BF%BC%EB%A6%AC%EB%A1%9C%EA%B7%B8-%EB%B3%B4%EA%B8%B0-%EC%84%A4%EC%A0%95)

### - [등록/수정/조회 API 만들기](https://github.com/monkeyDugi/monkeyDugiWiki/wiki/%EC%8A%A4%ED%94%84%EB%A7%81-%EB%B6%80%ED%8A%B8%EC%99%80-AWS%EB%A1%9C-%ED%98%BC%EC%9E%90-%EA%B5%AC%ED%98%84%ED%95%98%EB%8A%94-%EC%9B%B9-%EC%84%9C%EB%B9%84%EC%8A%A4#%EB%93%B1%EB%A1%9D%EC%88%98%EC%A0%95%EC%A1%B0%ED%9A%8C-api-%EB%A7%8C%EB%93%A4%EA%B8%B0)
- [API를 만들기 위해서는 총 3개의 클래스가 필요하다](https://github.com/monkeyDugi/monkeyDugiWiki/wiki/%EC%8A%A4%ED%94%84%EB%A7%81-%EB%B6%80%ED%8A%B8%EC%99%80-AWS%EB%A1%9C-%ED%98%BC%EC%9E%90-%EA%B5%AC%ED%98%84%ED%95%98%EB%8A%94-%EC%9B%B9-%EC%84%9C%EB%B9%84%EC%8A%A4#--api%EB%A5%BC-%EB%A7%8C%EB%93%A4%EA%B8%B0-%EC%9C%84%ED%95%B4%EC%84%9C%EB%8A%94-%EC%B4%9D-3%EA%B0%9C%EC%9D%98-%ED%81%B4%EB%9E%98%EC%8A%A4%EA%B0%80-%ED%95%84%EC%9A%94%ED%95%98%EB%8B%A4page101)
- [로직 처리는 어디서 할까?](https://github.com/monkeyDugi/monkeyDugiWiki/wiki/%EC%8A%A4%ED%94%84%EB%A7%81-%EB%B6%80%ED%8A%B8%EC%99%80-AWS%EB%A1%9C-%ED%98%BC%EC%9E%90-%EA%B5%AC%ED%98%84%ED%95%98%EB%8A%94-%EC%9B%B9-%EC%84%9C%EB%B9%84%EC%8A%A4#--%EB%A1%9C%EC%A7%81-%EC%B2%98%EB%A6%AC%EB%8A%94-%EC%96%B4%EB%94%94%EC%84%9C-%ED%95%A0%EA%B9%8Cpage101)
- [Dto와 Entity 클래스](https://github.com/monkeyDugi/monkeyDugiWiki/wiki/%EC%8A%A4%ED%94%84%EB%A7%81-%EB%B6%80%ED%8A%B8%EC%99%80-AWS%EB%A1%9C-%ED%98%BC%EC%9E%90-%EA%B5%AC%ED%98%84%ED%95%98%EB%8A%94-%EC%9B%B9-%EC%84%9C%EB%B9%84%EC%8A%A4#--dto%EC%99%80-entity-%ED%81%B4%EB%9E%98%EC%8A%A4page108)

### - [영속성 컨텍스트](https://github.com/monkeyDugi/monkeyDugiWiki/wiki/%EC%8A%A4%ED%94%84%EB%A7%81-%EB%B6%80%ED%8A%B8%EC%99%80-AWS%EB%A1%9C-%ED%98%BC%EC%9E%90-%EA%B5%AC%ED%98%84%ED%95%98%EB%8A%94-%EC%9B%B9-%EC%84%9C%EB%B9%84%EC%8A%A4#--%EC%98%81%EC%86%8D%EC%84%B1-%EC%BB%A8%ED%85%8D%EC%8A%A4%ED%8A%B8page113)
### - [TestRestTemplate](https://github.com/monkeyDugi/monkeyDugiWiki/wiki/%EC%8A%A4%ED%94%84%EB%A7%81-%EB%B6%80%ED%8A%B8%EC%99%80-AWS%EB%A1%9C-%ED%98%BC%EC%9E%90-%EA%B5%AC%ED%98%84%ED%95%98%EB%8A%94-%EC%9B%B9-%EC%84%9C%EB%B9%84%EC%8A%A4#--testresttemplate%EB%9E%80)
### - [HttpEntity란](https://github.com/monkeyDugi/monkeyDugiWiki/wiki/%EC%8A%A4%ED%94%84%EB%A7%81-%EB%B6%80%ED%8A%B8%EC%99%80-AWS%EB%A1%9C-%ED%98%BC%EC%9E%90-%EA%B5%AC%ED%98%84%ED%95%98%EB%8A%94-%EC%9B%B9-%EC%84%9C%EB%B9%84%EC%8A%A4#--testresttemplate%EB%9E%80)
### - [IOC란](https://github.com/monkeyDugi/monkeyDugiWiki/wiki/%EC%8A%A4%ED%94%84%EB%A7%81-%EB%B6%80%ED%8A%B8%EC%99%80-AWS%EB%A1%9C-%ED%98%BC%EC%9E%90-%EA%B5%AC%ED%98%84%ED%95%98%EB%8A%94-%EC%9B%B9-%EC%84%9C%EB%B9%84%EC%8A%A4#--ioc%EB%9E%80inversion-of-control-%EC%A0%9C%EC%96%B4%EC%9D%98-%EC%97%AD%EC%A0%84)
### - [DI란](https://github.com/monkeyDugi/monkeyDugiWiki/wiki/%EC%8A%A4%ED%94%84%EB%A7%81-%EB%B6%80%ED%8A%B8%EC%99%80-AWS%EB%A1%9C-%ED%98%BC%EC%9E%90-%EA%B5%AC%ED%98%84%ED%95%98%EB%8A%94-%EC%9B%B9-%EC%84%9C%EB%B9%84%EC%8A%A4#--didependency-injection-%EC%9D%98%EC%A1%B4%EC%84%B1-%EC%A3%BC%EC%9E%85)
### - [JPA Auditing으로 생성시간/수정시간 자동화 하기](https://github.com/monkeyDugi/monkeyDugiWiki/wiki/%EC%8A%A4%ED%94%84%EB%A7%81-%EB%B6%80%ED%8A%B8%EC%99%80-AWS%EB%A1%9C-%ED%98%BC%EC%9E%90-%EA%B5%AC%ED%98%84%ED%95%98%EB%8A%94-%EC%9B%B9-%EC%84%9C%EB%B9%84%EC%8A%A4#--jpa-auditing%EC%9C%BC%EB%A1%9C-%EC%83%9D%EC%84%B1%EC%8B%9C%EA%B0%84%EC%88%98%EC%A0%95%EC%8B%9C%EA%B0%84-%EC%9E%90%EB%8F%99%ED%99%94-%ED%95%98%EA%B8%B0-1)
### - [프론트 상식](https://github.com/monkeyDugi/monkeyDugiWiki/wiki/%EC%8A%A4%ED%94%84%EB%A7%81-%EB%B6%80%ED%8A%B8%EC%99%80-AWS%EB%A1%9C-%ED%98%BC%EC%9E%90-%EA%B5%AC%ED%98%84%ED%95%98%EB%8A%94-%EC%9B%B9-%EC%84%9C%EB%B9%84%EC%8A%A4#%ED%94%84%EB%A1%A0%ED%8A%B8-%EC%83%81%EC%8B%9D)
- [머스테치](https://github.com/monkeyDugi/monkeyDugiWiki/wiki/%EC%8A%A4%ED%94%84%EB%A7%81-%EB%B6%80%ED%8A%B8%EC%99%80-AWS%EB%A1%9C-%ED%98%BC%EC%9E%90-%EA%B5%AC%ED%98%84%ED%95%98%EB%8A%94-%EC%9B%B9-%EC%84%9C%EB%B9%84%EC%8A%A4#--%EB%A8%B8%EC%8A%A4%ED%85%8C%EC%B9%98)
- [페이지 로딩 속도 높이기](https://github.com/monkeyDugi/monkeyDugiWiki/wiki/%EC%8A%A4%ED%94%84%EB%A7%81-%EB%B6%80%ED%8A%B8%EC%99%80-AWS%EB%A1%9C-%ED%98%BC%EC%9E%90-%EA%B5%AC%ED%98%84%ED%95%98%EB%8A%94-%EC%9B%B9-%EC%84%9C%EB%B9%84%EC%8A%A4#--%ED%8E%98%EC%9D%B4%EC%A7%80-%EB%A1%9C%EB%94%A9-%EC%86%8D%EB%8F%84-%EB%86%92%EC%9D%B4%EA%B8%B0)
- [정적파일(.css, .js, .png.....) 기본경로](https://github.com/monkeyDugi/monkeyDugiWiki/wiki/%EC%8A%A4%ED%94%84%EB%A7%81-%EB%B6%80%ED%8A%B8%EC%99%80-AWS%EB%A1%9C-%ED%98%BC%EC%9E%90-%EA%B5%AC%ED%98%84%ED%95%98%EB%8A%94-%EC%9B%B9-%EC%84%9C%EB%B9%84%EC%8A%A4#--%EC%A0%95%EC%A0%81%ED%8C%8C%EC%9D%BCcss-js-png-%EA%B8%B0%EB%B3%B8%EA%B2%BD%EB%A1%9C)
- [각 js 파일의 유효범위 만들기](https://github.com/monkeyDugi/monkeyDugiWiki/wiki/%EC%8A%A4%ED%94%84%EB%A7%81-%EB%B6%80%ED%8A%B8%EC%99%80-AWS%EB%A1%9C-%ED%98%BC%EC%9E%90-%EA%B5%AC%ED%98%84%ED%95%98%EB%8A%94-%EC%9B%B9-%EC%84%9C%EB%B9%84%EC%8A%A4#--%EA%B0%81-js-%ED%8C%8C%EC%9D%BC%EC%9D%98-%EC%9C%A0%ED%9A%A8%EB%B2%94%EC%9C%84-%EB%A7%8C%EB%93%A4%EA%B8%B0)
### - [쿼리관련 정보](https://github.com/monkeyDugi/monkeyDugiWiki/wiki/%EC%8A%A4%ED%94%84%EB%A7%81-%EB%B6%80%ED%8A%B8%EC%99%80-AWS%EB%A1%9C-%ED%98%BC%EC%9E%90-%EA%B5%AC%ED%98%84%ED%95%98%EB%8A%94-%EC%9B%B9-%EC%84%9C%EB%B9%84%EC%8A%A4#%EC%BF%BC%EB%A6%AC%EA%B4%80%EB%A0%A8-%EC%A0%95%EB%B3%B4)
### -[스프링 시큐리티와 OAuth2.0으로 구글 로그인 구현](https://github.com/monkeyDugi/monkeyDugiWiki/wiki/%EC%8A%A4%ED%94%84%EB%A7%81-%EB%B6%80%ED%8A%B8%EC%99%80-AWS%EB%A1%9C-%ED%98%BC%EC%9E%90-%EA%B5%AC%ED%98%84%ED%95%98%EB%8A%94-%EC%9B%B9-%EC%84%9C%EB%B9%84%EC%8A%A4#%EC%8A%A4%ED%94%84%EB%A7%81-%EC%8B%9C%ED%81%90%EB%A6%AC%ED%8B%B0%EC%99%80-oauth20%EC%9C%BC%EB%A1%9C-%EA%B5%AC%EA%B8%80-%EB%A1%9C%EA%B7%B8%EC%9D%B8-%EA%B5%AC%ED%98%84)
- [소셜로그인을 사용하는 이유](https://github.com/monkeyDugi/monkeyDugiWiki/wiki/%EC%8A%A4%ED%94%84%EB%A7%81-%EB%B6%80%ED%8A%B8%EC%99%80-AWS%EB%A1%9C-%ED%98%BC%EC%9E%90-%EA%B5%AC%ED%98%84%ED%95%98%EB%8A%94-%EC%9B%B9-%EC%84%9C%EB%B9%84%EC%8A%A4#--%EC%86%8C%EC%85%9C%EB%A1%9C%EA%B7%B8%EC%9D%B8%EC%9D%84-%EC%82%AC%EC%9A%A9%ED%95%98%EB%8A%94-%EC%9D%B4%EC%9C%A0)
- [구글 서비스 등록](https://github.com/monkeyDugi/monkeyDugiWiki/wiki/%EC%8A%A4%ED%94%84%EB%A7%81-%EB%B6%80%ED%8A%B8%EC%99%80-AWS%EB%A1%9C-%ED%98%BC%EC%9E%90-%EA%B5%AC%ED%98%84%ED%95%98%EB%8A%94-%EC%9B%B9-%EC%84%9C%EB%B9%84%EC%8A%A4#--%EA%B5%AC%EA%B8%80-%EC%84%9C%EB%B9%84%EC%8A%A4-%EB%93%B1%EB%A1%9D)
- [스프링 시큐리티 설정](https://github.com/monkeyDugi/monkeyDugiWiki/wiki/%EC%8A%A4%ED%94%84%EB%A7%81-%EB%B6%80%ED%8A%B8%EC%99%80-AWS%EB%A1%9C-%ED%98%BC%EC%9E%90-%EA%B5%AC%ED%98%84%ED%95%98%EB%8A%94-%EC%9B%B9-%EC%84%9C%EB%B9%84%EC%8A%A4#--%EC%8A%A4%ED%94%84%EB%A7%81-%EC%8B%9C%ED%81%90%EB%A6%AC%ED%8B%B0-%EC%84%A4%EC%A0%95)
- [애플리케이션 재시작 시 로그인 세션 유지하기](https://github.com/monkeyDugi/monkeyDugiWiki/wiki/%EC%8A%A4%ED%94%84%EB%A7%81-%EB%B6%80%ED%8A%B8%EC%99%80-AWS%EB%A1%9C-%ED%98%BC%EC%9E%90-%EA%B5%AC%ED%98%84%ED%95%98%EB%8A%94-%EC%9B%B9-%EC%84%9C%EB%B9%84%EC%8A%A4#--%EC%95%A0%ED%94%8C%EB%A6%AC-%EC%BC%80%EC%9D%B4%EC%85%98-%EC%9E%AC%EC%8B%9C%EC%9E%91-%EC%8B%9C-%EB%A1%9C%EA%B7%B8%EC%9D%B8-%EC%84%B8%EC%85%98-%EC%9C%A0%EC%A7%80%ED%95%98%EA%B8%B0)
- [네이버 서비스 등록](https://github.com/monkeyDugi/monkeyDugiWiki/wiki/%EC%8A%A4%ED%94%84%EB%A7%81-%EB%B6%80%ED%8A%B8%EC%99%80-AWS%EB%A1%9C-%ED%98%BC%EC%9E%90-%EA%B5%AC%ED%98%84%ED%95%98%EB%8A%94-%EC%9B%B9-%EC%84%9C%EB%B9%84%EC%8A%A4#--%EB%84%A4%EC%9D%B4%EB%B2%84-%EC%84%9C%EB%B9%84%EC%8A%A4-%EB%93%B1%EB%A1%9D%ED%95%98%EA%B8%B0page204)

### - [아마존 리눅스 1 서버 설정](https://github.com/monkeyDugi/monkeyDugiWiki/wiki/%EC%8A%A4%ED%94%84%EB%A7%81-%EB%B6%80%ED%8A%B8%EC%99%80-AWS%EB%A1%9C-%ED%98%BC%EC%9E%90-%EA%B5%AC%ED%98%84%ED%95%98%EB%8A%94-%EC%9B%B9-%EC%84%9C%EB%B9%84%EC%8A%A4#--%EC%95%84%EB%A7%88%EC%A1%B4-%EB%A6%AC%EB%88%85%EC%8A%A4-1-%EC%84%9C%EB%B2%84-%EC%84%A4%EC%A0%95-1)
- [java8 설치](https://github.com/monkeyDugi/monkeyDugiWiki/wiki/%EC%8A%A4%ED%94%84%EB%A7%81-%EB%B6%80%ED%8A%B8%EC%99%80-AWS%EB%A1%9C-%ED%98%BC%EC%9E%90-%EA%B5%AC%ED%98%84%ED%95%98%EB%8A%94-%EC%9B%B9-%EC%84%9C%EB%B9%84%EC%8A%A4#--java8-%EC%84%A4%EC%B9%98)
- [타임존 변경](https://github.com/monkeyDugi/monkeyDugiWiki/wiki/%EC%8A%A4%ED%94%84%EB%A7%81-%EB%B6%80%ED%8A%B8%EC%99%80-AWS%EB%A1%9C-%ED%98%BC%EC%9E%90-%EA%B5%AC%ED%98%84%ED%95%98%EB%8A%94-%EC%9B%B9-%EC%84%9C%EB%B9%84%EC%8A%A4#--%ED%83%80%EC%9E%84%EC%A1%B4-%EB%B3%80%EA%B2%BD%EA%B8%B0%EB%B3%B8-%EC%84%9C%EB%B2%84-%EC%8B%9C%EA%B0%84%EC%9D%B4-%EB%AF%B8%EA%B5%AD%EC%9C%BC%EB%A1%9C-%EB%90%98%EC%96%B4-%EC%9E%88%EA%B8%B0-%EB%95%8C%EB%AC%B8%EC%97%90-%ED%95%9C%EA%B5%AD-%EC%8B%9C%EA%B0%84%EB%8C%80%EB%A1%9C-%EC%84%A4%EC%A0%95)
- [Hostname 변경](https://github.com/monkeyDugi/monkeyDugiWiki/wiki/%EC%8A%A4%ED%94%84%EB%A7%81-%EB%B6%80%ED%8A%B8%EC%99%80-AWS%EB%A1%9C-%ED%98%BC%EC%9E%90-%EA%B5%AC%ED%98%84%ED%95%98%EB%8A%94-%EC%9B%B9-%EC%84%9C%EB%B9%84%EC%8A%A4#--hostname-%EB%B3%80%EA%B2%BD%EC%84%9C%EB%B2%84%EC%9D%98-%EB%B3%84%EB%AA%85-%EC%84%A4%EC%A0%95)
- [/etc/hosts에 변경한 hostname 등록](https://github.com/monkeyDugi/monkeyDugiWiki/wiki/%EC%8A%A4%ED%94%84%EB%A7%81-%EB%B6%80%ED%8A%B8%EC%99%80-AWS%EB%A1%9C-%ED%98%BC%EC%9E%90-%EA%B5%AC%ED%98%84%ED%95%98%EB%8A%94-%EC%9B%B9-%EC%84%9C%EB%B9%84%EC%8A%A4#--etchosts%EC%97%90-%EB%B3%80%EA%B2%BD%ED%95%9C-hostname-%EB%93%B1%EB%A1%9D)

### - [아마존 RDS](https://github.com/monkeyDugi/monkeyDugiWiki/wiki/%EC%8A%A4%ED%94%84%EB%A7%81-%EB%B6%80%ED%8A%B8%EC%99%80-AWS%EB%A1%9C-%ED%98%BC%EC%9E%90-%EA%B5%AC%ED%98%84%ED%95%98%EB%8A%94-%EC%9B%B9-%EC%84%9C%EB%B9%84%EC%8A%A4#--%EC%95%84%EB%A7%88%EC%A1%B4-rds-1)
- [RDS 설정완료 후 쿼리로 설정 확인](https://github.com/monkeyDugi/monkeyDugiWiki/wiki/%EC%8A%A4%ED%94%84%EB%A7%81-%EB%B6%80%ED%8A%B8%EC%99%80-AWS%EB%A1%9C-%ED%98%BC%EC%9E%90-%EA%B5%AC%ED%98%84%ED%95%98%EB%8A%94-%EC%9B%B9-%EC%84%9C%EB%B9%84%EC%8A%A4#--rds-%EC%84%A4%EC%A0%95%EC%99%84%EB%A3%8C-%ED%9B%84-%EC%BF%BC%EB%A6%AC%EB%A1%9C-%EC%84%A4%EC%A0%95-%ED%99%95%EC%9D%B8)
- [EC2에서 RDS 접근하기](https://github.com/monkeyDugi/monkeyDugiWiki/wiki/%EC%8A%A4%ED%94%84%EB%A7%81-%EB%B6%80%ED%8A%B8%EC%99%80-AWS%EB%A1%9C-%ED%98%BC%EC%9E%90-%EA%B5%AC%ED%98%84%ED%95%98%EB%8A%94-%EC%9B%B9-%EC%84%9C%EB%B9%84%EC%8A%A4#--ec2%EC%97%90%EC%84%9C-rds-%EC%A0%91%EA%B7%BC%ED%95%98%EA%B8%B0)

### -[EC2 서버에 프로젝트 배포하기](https://github.com/monkeyDugi/monkeyDugiWiki/wiki/%EC%8A%A4%ED%94%84%EB%A7%81-%EB%B6%80%ED%8A%B8%EC%99%80-AWS%EB%A1%9C-%ED%98%BC%EC%9E%90-%EA%B5%AC%ED%98%84%ED%95%98%EB%8A%94-%EC%9B%B9-%EC%84%9C%EB%B9%84%EC%8A%A4#--ec2-%EC%84%9C%EB%B2%84%EC%97%90-%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8-%EB%B0%B0%ED%8F%AC%ED%95%98%EA%B8%B0)
- [EC2에 소스클론](https://github.com/monkeyDugi/monkeyDugiWiki/wiki/%EC%8A%A4%ED%94%84%EB%A7%81-%EB%B6%80%ED%8A%B8%EC%99%80-AWS%EB%A1%9C-%ED%98%BC%EC%9E%90-%EA%B5%AC%ED%98%84%ED%95%98%EB%8A%94-%EC%9B%B9-%EC%84%9C%EB%B9%84%EC%8A%A4#--ec2%EC%97%90-%EC%86%8C%EC%8A%A4-%ED%81%B4%EB%A1%A0)
- [배포 스크립트 만들기](https://github.com/monkeyDugi/monkeyDugiWiki/wiki/%EC%8A%A4%ED%94%84%EB%A7%81-%EB%B6%80%ED%8A%B8%EC%99%80-AWS%EB%A1%9C-%ED%98%BC%EC%9E%90-%EA%B5%AC%ED%98%84%ED%95%98%EB%8A%94-%EC%9B%B9-%EC%84%9C%EB%B9%84%EC%8A%A4#--%EB%B0%B0%ED%8F%AC-%EC%8A%A4%ED%81%AC%EB%A6%BD%ED%8A%B8-%EB%A7%8C%EB%93%A4%EA%B8%B0)
  - [properties 파일](https://github.com/monkeyDugi/monkeyDugiWiki/wiki/%EC%8A%A4%ED%94%84%EB%A7%81-%EB%B6%80%ED%8A%B8%EC%99%80-AWS%EB%A1%9C-%ED%98%BC%EC%9E%90-%EA%B5%AC%ED%98%84%ED%95%98%EB%8A%94-%EC%9B%B9-%EC%84%9C%EB%B9%84%EC%8A%A4#--properties-%ED%8C%8C%EC%9D%BC%EC%97%90-%EA%B4%80%ED%95%98%EC%97%AC)
- [스프링부트 프로젝트로 RDS 접근하기](https://github.com/monkeyDugi/monkeyDugiWiki/wiki/%EC%8A%A4%ED%94%84%EB%A7%81-%EB%B6%80%ED%8A%B8%EC%99%80-AWS%EB%A1%9C-%ED%98%BC%EC%9E%90-%EA%B5%AC%ED%98%84%ED%95%98%EB%8A%94-%EC%9B%B9-%EC%84%9C%EB%B9%84%EC%8A%A4#--%EC%8A%A4%ED%94%84%EB%A6%BD%EB%B6%80%ED%8A%B8-%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8%EB%A1%9C-rds-%EC%A0%91%EA%B7%BC%ED%95%98%EA%B8%B0p306%EC%B0%B8%EA%B3%A0)
- [EC2에서 소셜 로그인 하기](https://github.com/monkeyDugi/monkeyDugiWiki/wiki/%EC%8A%A4%ED%94%84%EB%A7%81-%EB%B6%80%ED%8A%B8%EC%99%80-AWS%EB%A1%9C-%ED%98%BC%EC%9E%90-%EA%B5%AC%ED%98%84%ED%95%98%EB%8A%94-%EC%9B%B9-%EC%84%9C%EB%B9%84%EC%8A%A4#--ec2%EC%97%90%EC%84%9C-%EC%86%8C%EC%85%9C-%EB%A1%9C%EA%B7%B8%EC%9D%B8-%ED%95%98%EA%B8%B0p311%EC%B0%B8%EA%B3%A0)

### -[코드가 푸시되면 자등으로 배포하기](https://github.com/monkeyDugi/monkeyDugiWiki/wiki/%EC%8A%A4%ED%94%84%EB%A7%81-%EB%B6%80%ED%8A%B8%EC%99%80-AWS%EB%A1%9C-%ED%98%BC%EC%9E%90-%EA%B5%AC%ED%98%84%ED%95%98%EB%8A%94-%EC%9B%B9-%EC%84%9C%EB%B9%84%EC%8A%A4#%EC%BD%94%EB%93%9C%EA%B0%80-%ED%91%B8%EC%8B%9C%EB%90%98%EB%A9%B4-%EC%9E%90%EB%93%B1%EC%9C%BC%EB%A1%9C-%EB%B0%B0%ED%8F%AC%ED%95%98%EA%B8%B0)
- [Travis CI 배포 자동화(p.322 참고)](https://github.com/monkeyDugi/monkeyDugiWiki/wiki/%EC%8A%A4%ED%94%84%EB%A7%81-%EB%B6%80%ED%8A%B8%EC%99%80-AWS%EB%A1%9C-%ED%98%BC%EC%9E%90-%EA%B5%AC%ED%98%84%ED%95%98%EB%8A%94-%EC%9B%B9-%EC%84%9C%EB%B9%84%EC%8A%A4#travis-ci-%EB%B0%B0%ED%8F%AC-%EC%9E%90%EB%8F%99%ED%99%94p322-%EC%B0%B8%EA%B3%A0)
- [Travis CI와 AWS S3 연동하기(p.327참고)](https://github.com/monkeyDugi/monkeyDugiWiki/wiki/%EC%8A%A4%ED%94%84%EB%A7%81-%EB%B6%80%ED%8A%B8%EC%99%80-AWS%EB%A1%9C-%ED%98%BC%EC%9E%90-%EA%B5%AC%ED%98%84%ED%95%98%EB%8A%94-%EC%9B%B9-%EC%84%9C%EB%B9%84%EC%8A%A4#--travis-ci%EC%99%80-aws-s3-%EC%97%B0%EB%8F%99%ED%95%98%EA%B8%B0p327%EC%B0%B8%EA%B3%A0)
- [Travis CI와 AWS S3, CodeDeploy 연동하기(p.341참고)](https://github.com/monkeyDugi/monkeyDugiWiki/wiki/%EC%8A%A4%ED%94%84%EB%A7%81-%EB%B6%80%ED%8A%B8%EC%99%80-AWS%EB%A1%9C-%ED%98%BC%EC%9E%90-%EA%B5%AC%ED%98%84%ED%95%98%EB%8A%94-%EC%9B%B9-%EC%84%9C%EB%B9%84%EC%8A%A4#--travis-ci%EC%99%80-aws-s3-codedeploy-%EC%97%B0%EB%8F%99%ED%95%98%EA%B8%B0p341%EC%B0%B8%EA%B3%A0)
- [ IAM의 역할과 사용자](https://github.com/monkeyDugi/monkeyDugiWiki/wiki/%EC%8A%A4%ED%94%84%EB%A7%81-%EB%B6%80%ED%8A%B8%EC%99%80-AWS%EB%A1%9C-%ED%98%BC%EC%9E%90-%EA%B5%AC%ED%98%84%ED%95%98%EB%8A%94-%EC%9B%B9-%EC%84%9C%EB%B9%84%EC%8A%A4#--iam%EC%9D%98-%EC%97%AD%ED%95%A0%EA%B3%BC-%EC%82%AC%EC%9A%A9%EC%9E%90)
- [CodeDeploy 에이전트 설치](https://github.com/monkeyDugi/monkeyDugiWiki/wiki/%EC%8A%A4%ED%94%84%EB%A7%81-%EB%B6%80%ED%8A%B8%EC%99%80-AWS%EB%A1%9C-%ED%98%BC%EC%9E%90-%EA%B5%AC%ED%98%84%ED%95%98%EB%8A%94-%EC%9B%B9-%EC%84%9C%EB%B9%84%EC%8A%A4#--codedeploy-%EC%97%90%EC%9D%B4%EC%A0%84%ED%8A%B8-%EC%84%A4%EC%B9%98)
- [codedeploy 에러](https://github.com/monkeyDugi/monkeyDugiWiki/wiki/%EC%8A%A4%ED%94%84%EB%A7%81-%EB%B6%80%ED%8A%B8%EC%99%80-AWS%EB%A1%9C-%ED%98%BC%EC%9E%90-%EA%B5%AC%ED%98%84%ED%95%98%EB%8A%94-%EC%9B%B9-%EC%84%9C%EB%B9%84%EC%8A%A4#--codedeploy-%EC%97%90%EB%9F%AC)
- [codedeploy 로그 확인하기](https://github.com/monkeyDugi/monkeyDugiWiki/wiki/%EC%8A%A4%ED%94%84%EB%A7%81-%EB%B6%80%ED%8A%B8%EC%99%80-AWS%EB%A1%9C-%ED%98%BC%EC%9E%90-%EA%B5%AC%ED%98%84%ED%95%98%EB%8A%94-%EC%9B%B9-%EC%84%9C%EB%B9%84%EC%8A%A4#--codedeploy-%EB%A1%9C%EA%B7%B8-%ED%99%95%EC%9D%B8%ED%95%98%EA%B8%B0)

### - [무중단 배포하기](https://github.com/monkeyDugi/monkeyDugiWiki/wiki/%EC%8A%A4%ED%94%84%EB%A7%81-%EB%B6%80%ED%8A%B8%EC%99%80-AWS%EB%A1%9C-%ED%98%BC%EC%9E%90-%EA%B5%AC%ED%98%84%ED%95%98%EB%8A%94-%EC%9B%B9-%EC%84%9C%EB%B9%84%EC%8A%A4#%EB%AC%B4%EC%A4%91%EB%8B%A8-%EB%B0%B0%ED%8F%AC%ED%95%98%EA%B8%B0p369-%EC%B0%B8%EA%B3%A0)
- [무중단 배포란](https://github.com/monkeyDugi/monkeyDugiWiki/wiki/%EC%8A%A4%ED%94%84%EB%A7%81-%EB%B6%80%ED%8A%B8%EC%99%80-AWS%EB%A1%9C-%ED%98%BC%EC%9E%90-%EA%B5%AC%ED%98%84%ED%95%98%EB%8A%94-%EC%9B%B9-%EC%84%9C%EB%B9%84%EC%8A%A4#--%EB%AC%B4%EC%A4%91%EB%8B%A8-%EB%B0%B0%ED%8F%AC%EB%9E%80)]
- [엔진엑스를 이용하여 무중단 배포](https://github.com/monkeyDugi/monkeyDugiWiki/wiki/%EC%8A%A4%ED%94%84%EB%A7%81-%EB%B6%80%ED%8A%B8%EC%99%80-AWS%EB%A1%9C-%ED%98%BC%EC%9E%90-%EA%B5%AC%ED%98%84%ED%95%98%EB%8A%94-%EC%9B%B9-%EC%84%9C%EB%B9%84%EC%8A%A4#--%EC%97%94%EC%A7%84%EC%97%91%EC%8A%A4%EB%A5%BC-%EC%9D%B4%EC%9A%A9%ED%95%98%EC%97%AC-%EB%AC%B4%EC%A4%91%EB%8B%A8-%EB%B0%B0%ED%8F%AC)

### - [기타](https://github.com/monkeyDugi/monkeyDugiWiki/wiki/%EC%8A%A4%ED%94%84%EB%A7%81-%EB%B6%80%ED%8A%B8%EC%99%80-AWS%EB%A1%9C-%ED%98%BC%EC%9E%90-%EA%B5%AC%ED%98%84%ED%95%98%EB%8A%94-%EC%9B%B9-%EC%84%9C%EB%B9%84%EC%8A%A4#--%EA%B8%B0%ED%83%80-1)
- [무중단 배포 및 배포 자동화에서 의문](https://github.com/monkeyDugi/monkeyDugiWiki/wiki/%EC%8A%A4%ED%94%84%EB%A7%81-%EB%B6%80%ED%8A%B8%EC%99%80-AWS%EB%A1%9C-%ED%98%BC%EC%9E%90-%EA%B5%AC%ED%98%84%ED%95%98%EB%8A%94-%EC%9B%B9-%EC%84%9C%EB%B9%84%EC%8A%A4#--%EB%AC%B4%EC%A4%91%EB%8B%A8-%EB%B0%B0%ED%8F%AC-%EB%B0%8F-%EB%B0%B0%ED%8F%AC-%EC%9E%90%EB%8F%99%ED%99%94%EC%97%90%EC%84%9C-%EC%9D%98%EB%AC%B8)

#

### 에러
#### - @RequiredArgsConstructor 에러
- 에러 메세지
```
variable amount not initialized in the default constructor private final int amount;
```

<br/>

- 원인
  - gradle -> wrapper -> gradle-wrapper.properties에 가보면 
    gradle 버전이 5.2.1이라서 gradle이 lombok을 제대로 가져오지 못했다. build.gradle 파일의 내용을 보면
    ```
    compile('org.projectlombok:lombok')
    ```
    이렇게 되어 있는데 4.10.2까지만 정상으로 동작한다.

<br/>

- 해결
  - gradle을 다운 그레이드 한다.
    ```
    $ gradlew wrapper --gradle -version 4.10.2
    ```
<br/>

#### - Invalid or corrupt jarfile
- 원인 : ./deploy.sh 파일에서 application.properties, 이후에 /home/app 이렇게 되면 공백이 있으면 안된다.

<br/>

#### - IllegalStateException: endPosTable already set (compileQuerydsl)
- queryDsl 때문에 위와 같은 에러 발생 시
  - 원인 : queryDsl의 디렉토리가 남아 있어서 간혹 발생하는 현상
  - 해결 : build.gradle에 추가
    ```
    clean {
    delete file(querydslSrcDir)
	} 
    ```

<br/>

#### - jar 파일 실행 시 cannot execute binary file 에러
ex)
```
nohup java -jar \
      -Dspring.config.location=classpath:/application.properties,classpath:/application-real.properties,/home/ec2-user/app/monkey-music-service/application-oauth.properties,/home/ec2-user/app/monkey-music-service/application-real-db.properties \
      -Dspring.profiles.active=real \
      # nohup 실행 시 CodeDeploy는 무한 대기
      # 이 이슈 해결을 위해 nohup.out 파일을 표준 입출력용으로 별도로 사용
      # 이렇게 하지 않으면 nohup.out 파일이 생기지 않고, CodeDeploy 로그에 표준 입출력이 출력 됨
      # nohup이 끝나기 전까지 CodeDeploy도 끝나지 않으니 꼭 이렇게 해야만 함
      $JAR_NAME > $REPOSITORY/nohup.out 2>&1 &
```
위에 $JAR_NAME > $REPOSITORY/nohup.out 2>&1 & 사이에 주석이 있으면 안되고, -Dspring 이전에는 줄바꿈 하지 말자. 됐다가 안됐다가 함.


#

### setter는 지양한다.
- 이유 : 
  - 해당 인스턴스 값들이 언제 어디서 변해야 하는지 코드상으로 구분이 불가능 하다.

<br/>

- 방안
  - 필드의 값 변경이 필요한 경우 명확한 목적과 의도를 나타내는 메서드를 추가해야만 한다.

<br/>

- 예시 : 주문 취소 메서드를 만든다
  - 잘못된 예
    ```java
    public class Order {
        public void setStatus(boolean status) {
            this.status = status;
        }
    }

    public void 주문서비스의_취소이벤트 () {
        order.setStatus(false);
    }
    ```

  - 올바른 예
    ```java
    public class Order {
        public void cancelOrder() {
            this.status = false;
        }
    }

    public void 주문서비스의_취소이벤트 () {
        order.cancelOrder();
    }
    ```

#

### 생성자 보다 Builder를 지향한다
- 생성자는 각 매개변수가 뭘 말하는지 알기 어렵다. 실수로 인자를 잘못 넣어도 전혀 에러가 아니기 때문에 실수가 생긴다.
  ```java
  public Example(string a, String b) {
      this.a = a;
      this.b = b;
  }
  // 이렇게 넣어도 전혀 문제가 없기 때문에 개발자가 실수를 범할 가능성이 높다
  new Example(b, a);
  ```

<br/>

- 빌더는 명확하게 어느 필드에 어떤 값을 넣어야 할지 알 수 있다.
  ```java
  Example.builder()
      .a(a)
      .b(b)
      .build();
  ```
#

### domain 패키지
- MyBatis에서 Dao
- Entity와 Repository를 같이 묶는 이유
  - Entity 클래스는 DB와 매핑되기 때문에 Repository 없이는 의미가 없기 때문에 항상 같이 다녀야 한다.
    나중에 프로젝트가 커져 분리를 할 때도 항상 같이 다녀야 한다.

#

### application.properties 설정
#### - 쿼리로그 보기 설정
```
# jpa 쿼리 로그
spring.jpa.show_sql=true
# MySQL 버전으로 쿼리 로그 설정
spring.jpa.properties.hibernate.dialect=org.hibernate.dialect.MySQL5InnoDBDialect
# 로컬에서만 사용할 테스트용 H2 웹 콘솔 활성화
spring.h2.console.enabled=true
```

#

### 등록/수정/조회 API 만들기
#### - API를 만들기 위해서는 총 3개의 클래스가 필요하다.(page.101)
1. Request 데이터를 받을 Dto
2. API 요청을 받을 Controller
3. 트랜잭션, 도메인 기능 간의 순서를 보장하는 Service

 내가 기존에 알던 방식과 다른 부분은 3번의 Service는 비지니스 로직을 처리하는 곳이 아니라 트랜잭션, 도메인 간 순서 보장의
 역할만 한다는 부분이다. 

<br/>

#### - 로직 처리는 어디서 할까?(page.101)
로직 처리는 Domain에서 하며 밑에 설명을 참고
- Web Layer
- Service Layer
- Repository Layer
- Dtos
- Domain Model

<br/>

#### - Dto와 Entity 클래스(page.108)
- Entity 클래스와 거의 비슷한 형태인데 따로 Dto 클래스를 두는 이유
1. Entity 클래스는 DB와 연결된 핵심 클래스로서 테이블이 생성되고, 스키마가 변경되는 클래스이다
2. 화면 변경은 굉장히 사소한 기능 변경인데 이를 위해 테이블과 연결된 Entity 클래스를 변경하는 것은 너무 큰 변경임
3. 수많은 서비스 클래스나 비지니스 로직들이 Entity 클래스를 기준으로 동작하기 때문에, 
   Entity 클래스가 변경되면 많은 영향을 끼친다.
4. 반면, Request, Response용으로 사용되는 Dot는 View를 위한 클래스라 수시로 변경되어도 된다.
5. 즉, View Layer와 DB Layer는 꼭 분리를 하자

<br/>

#### - 영속성 컨텍스트(page.113)
- 소스를 보면 repository에 update 날리는 부분이 없는데 update가 가능한이유는 영속성 컨텍스트 때문이다.
1. JPA의 영속성 컨텍스트 이기 때문이다.
2. 영속성 컨텍스트란 엔티티를 영구 저장하는 환경이다.
3. JPA의 핵심은 엔티티가 영속성 컨테이너에 있냐 아니냐 이다.
4. JPA의 엔티티 매니저가 활성화된 상태(Sptring Boot Jpa는 디폴트)로 트랜잭션 안에서 DB에서 데이터를 가져오면
    영속성 컨텍스트가 유지된 상태이다.
5. 이 상태에서 Entity 객체 값을 변경하면 트랜잭션이 끝나는 시점에 자동으로 update를 해서 update 쿼리를 날릴 필요가 없는 
   것 이다.
6. 이러한 개념을 더티체킹 이라고 한다.
```java
    @Transactional
    public Long update(Long id, PostsUpdateRequestDto requestDto) {
        Posts posts = postsRepository.findById(id).orElseThrow(() -> new
                IllegalArgumentException("해당 사용자가 없습니다. id=" + id));

        posts.update(requestDto.getTitle(), requestDto.getContent());

        return id;
    }
```

#

### - TestRestTemplate란
- @WebMvcTest의 경우 JPA기능이 작동하지 않기 때문에 사용하며, 스프링3.x부터 지원
- 실제로 컨테이너를 띄운다.
- 즉, @SpringBootTest(webEnvironment = SpringBootTest.WebEnvironment.RANDOM_PORT)  
  테스트 시 실제 톰캣을 띄울 때 사용이 된다.
```
TestRestTemplate(org.springframework.boot.test.web.client.TestRestTemplate)
```
![1](https://user-images.githubusercontent.com/53487385/72347197-eb06f300-371a-11ea-8952-6909c27fbc1f.PNG)

<br/>

### - HttpEntity란

1. HttpEntity는 Http 프로토콜 통신의 header, body정보를 저장할 수 있다.
2. 이를 상속받은 클래스로 ResponseEntity, RequestEntity가 있다.
3. 즉, 저장하는 것이 request이면 ReqeustEntity, response이면 ResoponseEntity가 관리 하게 된다.
[공문참고](https://docs.spring.io/spring/docs/current/javadoc-api/org/springframework/http/HttpEntity.html)

#

### - IOC란(Inversion Of Control, 제어의 역전)
- 의존성 주입(Dependency Injection) 해주는 일의 제어권이 Inversion(역적) 된 것
- 의존성 주입을 본인(SampleController)가 하는 것이 아니라 밖에서 하는 것  
1. java만을 이용한 코드의 기본적인 모양을 보면
```java
class SampleController {
    // 1. 생성하지 않고 선언만 하고
    private SampleRepository sampleRepository;
    // 2. 생성자로 OwnerRepository를 주입 받는다.
    public SampleController(SampleRepository sampleRepository) {
        this.sampleRepository = sampleRepository;
    }
    // 3. 주입 받은 SampleRepository를 사용한다.
    public void doSomething() {
        sampleRepository.save();
    }
}

class SampleControllerTest {
    // 4. 여기서 의존성 주입을 해주고 있다.
    @Test
    public void testDoSomthing() {
        SampleRepository sampleRepository = new SampleRepository();
        SampleController sampleController = new SampleController(sampleRepository);
        sampleController.doSomething();
    }
}
```
위와 같이 스프링을 사용하지 않고 예를 들어 보았다.

<br/>

2. 스프링 Ioc(Inversion of Control) 컨테이너(나중에 정리)
- Bean을 만들고 Bean사이의 의존성을 엮어주고, Bean을 제공 해주는 역할
(* Bean : 스프링이 관리하는 객체)
- 스프링 IoC컨테이너 안에 들어 있는 Bean끼리만 의존성 주입이 가능하다.

#

### - DI(Dependency Injection), 의존성 주입
- 필드(@Autowired)
```java
@Autowired
private SampleRepository sampleRepository;
```

<br/>

- 생성자
```java
private SampleRepository sampleRepository;

public SampleController(SampleRepository sampleRepository) {
    this.sampleRepository = sampleRepository;
}
```

<br/>

- setter
```java
private SampleRepository sampleRepository;

public void SetSampleRepository(SampleRepository sampleRepository) {
    this.sampleRepository = sampleRepository;
}
```
스프링에서는 생성자 주입 방식을 권장하는데 이유는  
[IOC란]의 1번을 참고 해보면, 반드시 SampleRepository가 있어야 SampleController를 사용할 수 있는  
상황을 만들 수 있기 때문에 안전하기 때문이다. 

#

### - JPA Auditing으로 생성시간/수정시간 자동화 하기
```java
/*
모든 Entity의 상위 클래스가 되어 Entity들의 createDate, modifiedDate를 자동으로 관리하는 역할
 */
package com.monkey.dugi.springboot.domain.posts;

@Getter
@MappedSuperclass // JPA Entity 클래스들이 BaseTimeEntity를 상속할 경우 필드들(createDate, modifiedDate)도 컬럼으로 인식하도록 함
@EntityListeners(AuditingEntityListener.class) // BaseTiemEntity클래스에 Auditing 기능 포함
public class BaseTimeEntity {

    @CreatedDate // Entity 저장 시 시간 자동 저장
    private LocalDateTime createDate;

    @LastModifiedDate // 조회한  Entity 값을 변경할 때 시간이 자동 저장
    private LocalDateTime modifiedDate;
}
```

<br/>

Apllaication.class에
```java
import org.springframework.data.jpa.repository.config.EnableJpaAuditing;
```

<br/>

- isAfter() : Entity의 날짜가 파라미터 날짜 보다 이후인지 판단
```java
assertThat(posts.getCreateDate()).isAfter(now);
```

#

### 프론트 상식
#### - 머스테치
- 머치테치란?(mustache)
  - JSP처럼 HTML을 만들어 주는 템플릿 엔진
  - 문법 간단
  - 로직 코드 사용 불가로 오직 View의 역할만 하여, 서버와 확실힌 분리
  - Mustache.js와 Mustache.java가 있어, 하나의 문법으로 클라이언트/서버 템플릿 모두 사용 가능
- 설치
  - 인텔리제이 플러그인에서 Hanldebars/Mustache 설치
  - build.gradle에 추가
```
compile('org.springframework.boot:spring-boot-starter-mustache')
```

<br/>

- .mustache 기본경로
```
src/main/resources/templates/어쩌구.mustache를 읽는다.
```

<br/>

- 기본 문법  

{{>layout/header}}
```html
{{>}} => 현재 머스테치 파일 기준으로 다른 파일 가져오기
```

<br/>

{{#posts}} : for문과 같은 List 순회  
{{title}} : List에서 뽑아낸 필드
```html
{{#posts}}
    <tr>
        <td>{{id}}</td>
        <td>{{title}}</td>
        <td>{{author}}</td>
        <td>{{modifiedDate}}</td>
    </tr>
{{/posts}}
```
            
<br/>

#### - 페이지 로딩 속도 높이기
- 기본적으로 화면 로딩은 head부분이 다 실행되고 body가 실행된다. 그렇기 때문에 로딩 속도를 높이기 위해서는
  css를 헤더 놓고, js를 body에 놓는게 좋다. 
  
<br/>

#### - 정적파일(.css, .js, .png.....) 기본경로
```
src/main/resources/templates/static/
```

<br/>

#### - 각 js 파일의 유효범위 만들기
- 예제코드1(올바르지 못함)  
  코드를보면 다른 js파일에서 동일한 함수를 초기화 했다. 결과는 html에서 늦게 실행된 .js파일의 init()이 실행된다.
  브라우저의 scope는 공용 공간이기 때문이다. 실무에서는 소스가 굉장히 많기 때문에 저런 일이 빈번하다.
  이를 방지하기 위한 코드를 다음 코드에서 살펴보자. 
```javascript
// index1.js
var init = function () {...}
var save = function () {...}

init()
==============================================
// index2.js
var init = function () {...}
var save = function () {...}

init()
```

<br/>

- 개선코드
이렇게 하면 해당 함수는 index1 객체 안에서만 유효하므로 다른 .js파일의 내용과 겹칠 일이 없어진다.
```javascript
var index1 = {
    init: function () {...},
    save: function () {...}
}

index1.init()
```  

#

### 쿼리관련 정보
- 규모가 있는 프로젝트에서 데이터 조회는 FK의 조인, 복잡한 조건 등으로 인해 Entity 클래스로만 처리하기
  쉽지 않기 때문에 querydsl, jooq, MyBatis 등을 추가로 사용한다.
  그리고 등록/수정/삭제 등은 SpringDataJpa를 사용하며, 
  querydsl 추천
  
  이유는
  1. 타입 안정성
  - 단순 문자열 쿼리가 아니라, 메서드 기반 쿼리이기 때문에 오타나 존재하지 않는 컬럼을 명시할 경우 IDE에서
    자동 검출. jooq은 가능하지만, MyBatis 불가  
    
  2. JPA를 사용하는 곳에서는 Querydsl을 많이 사용
  3. 레퍼런스가 많음
  
#

### 스프링 시큐리티와 OAuth2.0으로 구글 로그인 구현
#### - 소셜로그인을 사용하는 이유
- 소셜 로그인을 사용하면 보안, 비밀번호 찾기, 비밀번호 변경, 회원정보 변경, 인증 등의  
개발이 필요없이 구글이나 네이버 등의 기능을 사용하기 때문에 서비스 개발에만 집중할 수 있다.  

<br/>

- OAuth2 연동 방법이 스프링부트 1.5와 스프링부트2.x에서 다른데 apllication.properties의 정보를 보면  
- 스프링부트 1.5
```
google:
  client:
    clientId: 인증정보
    clientSecret: 인증정보
    accessTokenUri: https://accounts.google.com/o/oauth2/token
    userAuthorizationUri: https://accounts.google.com/o/oauth2/auth
    clientAuthenticationScheme: form
    scope: email.profile
  resource:
  userInfoUri: https://www.googleapis.com/oauth2/v2/userifo
```

<br/>

- 스프링부트 2.x
```
spring:
  security:
    oauth2:
      client:
        clientId: 인증정보
        clientSecret: 인증정보
```
스프링부트 2.x에서도 라이브러리를 사용하면 스프링부트1.5와 같은 설정 으로 사용할 수 있다.  
 ```
spring-security-oauth2-autoconfigure
```
하지만 스프링부트 2.x 방식인 Spring Security Oauth2 Client 라이브러리를 사용하는 것이 좋다.  
왜냐하면, 앞으로 기존에 스프링부트1.5 에서 사용되던 spring-security-oauth의 업데이트는 더 이상
없기 때문이다.          

<br/>

#### - 구글 서비스 등록
[구글 서비스 등록하기](https://console.cloud.google.com)(page.167참고)  

#### - 스프링 시큐리티 설정
- build.gradle에 추가
```
compile('org.springframework.boot:spring-boot-starter-oauth2-client') 
```

<br/>

#### - 애플리 케이션 재시작 시 로그인 세션 유지하기
- 세션이 내장 톰캣 메모리에 저장되기 때문에 서버 재시작 시 세션도 초기화 되기 때문에 로그인이 해제되게 된다.  

- 해결방법으로 데이터베이스에 세션 정보를 저장하는 방법이 있다.
  - 설정방법
    - build.grale에 의존성 추가
    ```
    compile('org.springframework.session:spring-session-jdbc')
    ```
    
    <br/>
    
    - application.properties에 세션 저장소를 jdbc로 선택
    ```
    spring.session.store-type=jdbc
    ```
    위와 같이 설정을 하면 jpa에 의해서 자동으로 SPRING_SESSION, SPRING_SESSION_ATTRIBUTES 테이블이 생성된다.

<br/>

#### - 네이버 서비스 등록하기(page.204)

#

### - 아마존 리눅스 1 서버 설정
#### - java8 설치
- java8 설치
```
$ sudo yum install -y java-1.8.0-openjdk-devel.x86_64
```

<br/>

- 인스턴스의 java 버전을 8로 변경
```androiddatabinding
$ sudo /usr/sbin/alternatives --config java
```

<br/>

- 사용하지 않는 java7제거(기본버전이 7이다)
```androiddatabinding
$ sudo yum remove java-1.7.0-openjdk

# 버젼 확인
$ java -version
```

<br/>

#### - 타임존 변경(기본 서버 시간이 미국으로 되어 있기 때문에 한국 시간대로 설정)
- 타임존 변경
```androiddatabinding
$ sudo rm /etc/localtime
$ sudo ln -s /usr/share/zoneinfo/Asia/Seoul /etc/localtime

# 변경된 시간 확인
$ date
```

<br/>

#### - Hostname 변경(서버의 별명 설정)
- 해당 파일 열어서 HOSTNAME부분을 원하는 이름으로 변경
```androiddatabinding
$ sudo vim /etc/sysconfig/network

# 완료 후 서버 재부팅
$ sudo rebbot
```

#### - /etc/hosts에 변경한 hostname 등록
- 호스트 주소를 찾을 때 가장 먼저 검색해 보는 곳이라고 한다. 등록하지 않으면 장애가 발생 가능성이 있다고 한다.
```androiddatabinding
$ sudo vim /etc/hosts

# 내용 추가
127.0.0.1   등록한 HOSTNAME
```

<br/>

- 등록확인
```androiddatabinding
curl 등록한 호스트 이름

# 등록 실패 시 (6) 에러
# 등록 성공 시 (7) 에러
```

#

### - 아마존 RDS
#### - RDS 설정완료 후 쿼리로 설정 확인
```
# 쿼리를 수행할 스키마(데이터베이스) 선택
use 웹 콘솔에서 지정한 데이터베이스명;

# 현재의 character_set, collaction 설정 확인
show variables like 'c%';

# character_set, collaction를 utf8mb4로 변경
ALTER DATABASE monkey_springboot2_webservice
CHARACTER SET = 'utf8mb4'
COLLATE = 'utf8mb4_general_ci';

# 타임존(한국시간으로 되었는지) 확인
select @@time_zone, now();
```

<br/>

#### - EC2에서 RDS 접근하기
- RDS를 사용하기 때문에 EC2에 mysql을 설치하지 않고 mysql cli만 설치한다
```
$ sudo yum install mysql
```

<br/>

- RDS에 접속하기
```androiddatabinding
- mysql -u 마스터계정 -p -h host주소(RDS 엔드포인트)
```

<br/>

#### - RDS 테이블 생성 꿀팁(실서버에서)
- 로컬에서 테스트 후 실 서버는 h2 DB가 아니기 때문에 자동 생성이 안된다. 하지만 테스트 돌린 후 작성된 쿼리 로그를 그대로 사용하면 된다.	
- db세션 테이블은 schema-mysql.sql의 쿼리를 복사해 생성해준다.

<br/>

#### - RDS 서버 접속 안될 때
- AWS 콘솔에서 설정도 다 되었고, cli나 툴에서 RDS 접속이 되는데 스프링부트를 빌드시켜 properties파일로 접속하려 할 때 (아래와 같은 에러)
  인터넷에 많은 자료가 있다. mysql과 mariadb가 같이 있으면 안된다. 문자타입 설정이 제대로 되지 않았다. 등, 하지만 난 모두 멀쩡...
	Caused by: java.sql.SQLException: Access denied for user 'ec2-user'@'172.31.43.160' (using password: YES)
	Current charset is UTF-8. If password has been set using other charset, consider using option 'passwordCharacterEncoding'

   -> CREATE USER 'ec2-user'@'172.31.43.160' IDENTIFIED BY 'qhtnddl!1';
      권한 설정을 해준다

#

### - EC2 서버에 프로젝트 배포하기
#### - EC2에 소스 클론
```
# EC2에 git 설치
$ sudo yum install git

# git 버젼 확인
$ git --version

# git clone할 디렉토리 생성
mkdir ~/app && mkdir ~/app/step1

# 디렉토리로 이동
$ cd ~/app/step1

# git clone하기
$ git clone 주소

# 테스트
$ ./gradlew test
```

<br/>

- 테스트 시 -bash: ./gralew: Permission denied 에러
```androiddatabinding
$ chmod +x ./gradlew
```

<br/>

#### - 배포 스크립트 만들기
- vim ~app/git/deploy.sh 생성
```shell script
#!/bin/bash

# 1 : 변수
REPOSITORY=/home/ec2-user/app/step1
PROJECT_NAME=springboot2-webservice

#2 $로 변수 사용
cd $REPOSITORY/$PROJECT_NAME

#3 디렉토리 이동 후 master 브랜치 최신 소스 받기
echo "> Git Pull"
git pull

#4 프로젝트 내부의 gradlew로 빌드 시작
echo "> 프로젝트 Build 시작"
./gradlew build

#5 디렉토리 이동
echo "> step1 디렉토리로 이동"
cd $REPOSITORY

#6 빌드 결과물인 .jar 파일을 복사해 jar 파일을 모아둔 곳으로 복사
echo "> Build 파일 복사"
cp $REPOSITORY/$PROJECT_NAME/build/libs/*.jar $REPOSITORY

#7 
echo "> 현재 구동중인 애플리케이션 pid 확인"
CURRENT_PID=$(pgrep -f ${PROJECT_NAME}*.jar)

#8 현재 구동 중인 프로세스가 있는지 없는지 판단해서 기능 수행
#  프로세스 id를 보고 실행 중인 프로세스가 있으면 해당 프로세스를 종료함
echo "> 현재 구동 중인 애플리케이션 pid: $CURRENT_PID"
if [ -z "$CURRENT_PID" ]; then
   echo "> 현재 구동 중인 애플리케이션이 없으므로 종료하지 않습니다."
else
   echo "> kill -15 $CURRENT_PID"
   kill -15 $CURRENT_PID
   sleep 5
fi

#9 새로 실행할 jar 파일명을 찾음
#  여러 jar 파일이 생기기 때문에 tail -n으로 가장 최신 jar파일을 변수에 저장
echo "> 새 애플리케이션 배포"
JAR_NAME=$(ls -tr $REPOSITORY/ | grep .jar | tail -n 1)

#10 찾은 jar 파일명으로 해당 jar 파일을 nohup으로 실행
#   스프링부트의 장점으로 외장 톰캣 설치 필요없음 즉, 바로 jar 파일로 (내장톰캣을 이용한) WAS 실행 가능
#   일반적으로 자바 실행 시 java -jar로 실행하지만 사용자가 터미널 접속을 끊으면 애플리케이션도 같이 종료됨.
#   그래서 터미널을 종료해도 애플리케이션이 구동될 수 있도록 nohup을 사용
echo "> JAR Name: $JAR_NAME"
nohup java -jar $REPOSITORY/$JAR_NAME 2>&1 &
```

<br/>

- 실행권한 추가
```shell script
$ chmod +x ./deploy.sh
```

<br/>

- 스크립트 실행
```shell script
$ ./deploy.sh
```

<br/>

- 실행되는 애플리케이션의 모든 로그 확인
```shell script
$ vim nohup.out
```

<br/>

- 외부 Security 파일 등록하기
  - 위의 상태로 빌드하면 ClientRegistrationRepository에러가 뜨는데 이유는 clientId, clientSecret이 필요한데 없어서 이다.
    로컬에서는 application-oauth.properties 파일이 있어 가능했지만, git에는 ignore시켰기 때문에 문제가 발생하는 것 이다.
    ```shell script
    vim /home/ec2-user/app/application-oauth.properties 파일을 만들고 로컬의 내용을 복사한다.
    
    파일을 불러오기 위해 deploy.sh 파일을 수정한다.
    ...
    nohup java -jar \ 
            -Dspring.config.location=classpath:/application.properties,/home/ec2-user/app/application-oauth.properties \
            $REPOSITORY/$JAR_NAME 2>&1 &
    ```
    주의 사항(./deploy.sh 시 Error:Unable to access jarfile)
    - nohup java -jar \ 부분에서 "\"이 표시는 다음 줄을 한줄로 인식하겠다는 의미인데   
      nohup jar \ -Dspring.config ....... 이렇게 사용하면 제대로 인식하지 못한다.
    
    <br/>
    
    - Write error in swap file에러
      - vim으로 파일을 생성하거나 수정하려 할 때 가끔 이와 같은 에러가 발생한다.  
        원인은 리눅스 하드의 용량이 꽉 차서 그렇다.
        
      - 해결방법 
      ```shell script
      해당 명령어로 용량 확인
      $ df
      
      필요없는 파일을 제거
      $ rm ........
      ```
  <br/>
  
   ##### - properties 파일에 관하여
    - 밑의 글 까지 포함한다면 총 3개의 properties 파일이 존재한다.  
      1. application.properties : 로컬 용으로 사용하는 것(h2 DB 사용)
      2. application-oauth.properties : 로컬, 서버에서 사용하는 소셜 로그인 설정   
      3. application-real.properties : 서버에서만 사용하는 것, applicatioin.properties와 다르게 서버에 있는 application-real-db까지 include한다.
      4. 의문 서버에서는 어차피 application.properties 파일을 안쓰는데 왜 서버의 deploy.sh에 설정을 할까?
         테스트 결과 설정 안해도 서버에서 정상동작 한다. test도 잘 돌아감.
         -> 나중에 어떤 설정들이 운영에서만 필요할지 알 수 없기 때문에(보안키, 암호화 키 등) 운영용으로 따로 별도로 관리 하는걸 추천.
      
<br/>

#### - 스프립부트 프로젝트로 RDS 접근하기(p.306참고)
- deploy.sh 수정
```shell script
nohup java -jar \
        -Dspring.config.location=classpath:/application.properties,/home/ec2-user/app/application-oauth.properties,/home/ec2-user/app/application-real-db.properties \
# applicatioin-real.properties 활성화
# application-real.properties의 spring.profiles.include=oauth,real-db 옵션으로 real-db도 활성화
        -Dspring.profiles.active=real \
        $REPOSITORY/$JAR_NAME 2>&1 &
```
- application-real-db.properties는 서버에만 따로 생성한다.
```shell script
# JPA로 테이블이 자동생성되는 옵션을 생성하지않음으로 지정
# RDS에는 실제 운영으로 사용될 테이블이니 절대 스프링부트에서 새로 만들지 않도록 해야함. 
# 이 옵션을 하지 않으면 자칫 테이블이 모두 새로 생성될 수도 있음
spring.jpa.hibernate.ddl-auto=none
# //rds주소:포트/database이름
spring.datasource.url=jdbc:mariadb://rds주소:포트/database이름
spring.datasource.username=db 계정
spring.datasource.password=db 계정 비밀번호
spring.datasource.driver-class-name=org.mariadb.jdbc.Driver
```

<br/>

#### - EC2에서 소셜 로그인 하기(p.311참고)
- 구글은 여러개 등록이 가능하여 로컬(개발), 실서버에서 모두 사용 가능하지만  
  네이버는 한개만 지원된다. 즉, 실서버를 등록하면 로컬에서는 안된다.
  
#

### 코드가 푸시되면 자등으로 배포하기
#### Travis CI 배포 자동화(p.322 참고)
[Travis 설정 링크](travis-ci.org)
- CI와 CD란 ?
  - CI(Continuous Integration - 지속정 통합)란 : push가 되면 자동으로 테스트와 빌드가 수행되는 **안정적인 배포 파일을 만드는 과정**
    - 더 이상 개발자가 merge를 직접할 필요가 없다. 푸시가 되면 자동으로 merge, 테스트 코드와 빌드가 수행되어 해당 소스가 완전한 상태라는 것을 알 수 있다.  
      그러기 위해서는 필수로 테스트 코드가 작성되어 있어야 한다.
  - CD(Continuous Deployment - 지속적 배포) : CI의 빌드 결과를 자동으로 운영 서버에 무중단 배포하는 과정
  - CI와 CD는 거의 한쌍으로 구축한다.

<br/>

- travie는 깃허브 무료 CI 서비스이며, 이와 비슷한 것으로 젠킨스도 있다. 젠킨스는 설치형으로 EC2 인스턴스가 하나 더 필요 함.

<br/>

- Travis CI 웹 사이트에서 설정 완료 후 .yml 파일에 travis 설정
```yaml
language: java
jdk:
  - openjdk8

# Travis CI를 어느 브랜치가 푸시될 때 수행할지 지정
# 현재 옵션은 오직 master 브랜치에 push될 때만 수행
branches:
  only:
    - master

# Travis CI 서버의 Home
# 그레이들을 통해 의존성을 받게 되면 이를 해당 디렉토리에 캐시하여, 같은 의존성은 다음 배포 때 부터 다시 받지 않도록 설정
cache:
  directories:
    - '$HOME/.m2/repository'
    - '$HOME/.gradle'

# master 브랜치에 푸시되었을 때 수행하는 명령어
# 여기서는 프로젝트 내부에 둔 gradlew을 통해 clean & build를 수행
script: "./gradlew clean build"

#CI 실행완료 시 메일로 알람
# Travis CI 실행 완료 시 자동으로 알림이 가도록 설정
notifications:
  email:
    recipients:
      - 본인 이메일
```
- push 후 Travis CI 에러(./gradlew: Permission denied)
  - [참고](https://stackoverflow.com/questions/33820638/travis-yml-gradlew-permission-denied)
  - 권한이 없다는 건데 Travis에서 해당 프로젝트의 ./gradlew에 접근하기 위해서는 따로 설정이 필요하다
    ```shell script
    # 권한 변경 후 push를 하면 Travis CI 가 잘 작동한다.
    $ git update-index --chmod=+x gradlew
    
    # 권한을 확인 해보면 gradlew 타입이 tree에서 blob(inary large object)으로 바뀌어 있다.
    $ git ls-tree HEAD
    ```

<br/>

#### - Travis CI와 AWS S3 연동하기(p.327참고)
- S3란
  - 파일서버로써 정적파일, 배포 파일등을 관리. 예를 들어 이미지 업로드를 구현한다면 S3를 사용한다.
  - git push하면 jar파일을 받아 저장하여 저장한 파일을 codeDeploy에 전달한다. codeDeploy에는 저장 기능이 없다.
  - codeDeploy가 빌드, 배포 모두 할 수 있지만(github에서 코드를 가져오는 기능이 있다.), 빌드없이 배포만 할 때,  
    유연하지 못하기 때문에 빌드는 Travis CI로 배포는 codeDeploy로 분리 하는 것이 좋다.  
    분리되어 있으면 예전에 빌드 되어진 jar 파일을 그대로 배포 할 수 있지만, codeDeploy가 빌드, 배포를 다 하면
    매번 빌드를 하기 때문에 유연하지 못하다.
    
    - AWS 서비스에 외부 서비스가 접근할 수 없기 때문에 IAM(Identity and Access)를 사용하여 Travis CI가 S3와 codeDeploy에 접근할 수 있도록 해야한다.

<br/>

#### - Travis CI와 AWS S3, CodeDeploy 연동하기(p.341참고)
- 배포 대상인 EC2가 AWS의 배포 시스템인 CodeDeploy와 연동 되게 IAM 역할을 생성해야 함.

<br/>

#### - IAM의 역할과 사용자
- 역할 : AWS 서비스에만 할당할 수 있는 권한으로 EC2, CodeDeploy 등
- 사용자 : AWS 서비스 외에 사용할 수 있는 권한으로 로컬PC, IDC서버 등

<br/>

#### - CodeDeploy 에이전트 설치
- codeDeploy란 : S3에 있는 것을 배포파일을 배포.  

- EC2에서 설치를 위해 명령어 입력
  ```shell script
  $ aws s3 cp s3://aws-codedeploy-ap-northeast-2/latest/install . --regino ap-northeast-2
  
  # 다운로드 완료 시 아래 메세지 나옴
  download: s3://aws-codedeploy-ap-northeas-2/latest/install to ./install
  
  # install 파일에 실행권한 추가
  $ chmod +x ./install
  
  # install 파일로 설치 시작
  $ sudo ./install auto
  
  # 설치 완료 후 Agent 정상 실행 확인
  $ sudo service codedeploy-agent status
  
  # 정상 시 아래 메세지 출력
  THE AWS CodeDeploy agent is running as PID xxxx 
  ```

  - IAM에 codedeploy 역할 등록(p.347참고)
  - 나머지는 책 참고
  - 전체적인 배포 순서
    - githup push -> travis CI 빌드 후 S3에 zip 파일 전송 -> zip파일은 EC2서버 step2/zip에 복사(CodeDeploy)되어 압축풀기
        
<br/>

#### - codedeploy 에러
- s3까지는 업로드가 되는데 배포가 안된다.  이유는 s3에서 codedeploy로 ec에 가져와야하는데 s3의 rigion은 서울, codedeploy의 region은   
  오하이오여서 가져오지 못했다.
![73754287-871a9c00-47a7-11ea-9203-090d7eb22255](https://user-images.githubusercontent.com/53487385/74035308-63509380-49fd-11ea-9387-a7fb63740af6.png)

<br/>

- 위와 비슷한 에러인데 실수로 s3 리전까지 오하이오로 바꿔 버리는 바람에 발생한 에러로 s3에 업로드를 못했다.
![73754287-871a9c00-47a7-11ea-9203-090d7eb22255](https://user-images.githubusercontent.com/53487385/74035308-63509380-49fd-11ea-9387-a7fb63740af6.png)

<br/>

- codedeploy에서 배포 정보를 보면 아래와 같은 에러가 발생하여 배포를 실패했다.  
  첫 번째 사진은 aws 콘솔에서 확인한 에러, 두 번째 사진은 Travis CI에서 확인한 에러로그이다.  
  Travis CI의 로그는 에러의 이유는 안나와서 당황...
![에러1](https://user-images.githubusercontent.com/53487385/74076528-cec94e00-4a5b-11ea-9368-10051ffca895.PNG)
![에러1-1](https://user-images.githubusercontent.com/53487385/74076541-e30d4b00-4a5b-11ea-9642-918cc1f8e0d1.PNG)  
  - 원인 : ec2 서버에 codedeploy 에이전트 설치 시 리젼을 서울로 했는데 콘솔의 codedeploy에서는 오하이오로 하여 발생  
           그래서 ec2 서버의 에이전트 리젼을 오하이오로 변경하여 주어 성공!!!
           ```
           us-east-2 : 지역을 이걸로(오하이오)로 했어야 하는데 서울로 한 것!!
           $ aws s3 cp s3://aws-codedeploy-us-east-2/latest/install . --region us-east-2
           ```
<br/>

#### - codedeploy 로그 확인하기
```shell script
$ cd /opt/codedeploy-agent/deployment-root
$ ll

# codedeploy ID
# 배포한 단위별로 배포 파일이 있음
# 즉, 배포 파일이 정상적으로 배포 되었는지 확인 가능
drwxr-xr-x 5 root root 4096 Feb  8 11:38 6ebc7274-2b0f-431d-a93f-7d46601a955c

drwxr-xr-x 2 root root 4096 Feb  8 11:38 deployment-instructions

# /codedeploy-agent-deployments.log 파일에 로그가 남는다.
# codedeploy로 이루어지는 배포 내용 중 표준 입/출력 내용은 모두 여기에 담김
# deploy.sh에 작성한 echo 내용도 표기 됨
drwxr-xr-x 2 root root 4096 Feb  8 11:24 deployment-logs

drwxr-xr-x 2 root root 4096 Feb  8 11:38 ongoing-deployment
````

#

### 무중단 배포하기(p.369 참고)
#### - 무중단 배포란
- 이전 까지는 Travis CI, CodeDeploy, S3를 이용하여 배포 자동화 환경을 구축했지만  
  배포시 마다 기존 Jar를 종료하고 새로운 Jar를 실행 시키기 때문에 서비스가 종료된다.  
  24시간 중단되면 안되는 서비스에서는 중지 되면 안된다.  
  ex) 배민, 카카오, 네이버, 구글 등등
  
- 지금도 자동화를 하지 않는 곳은 굉장히 많은 것 같다. 현재 내가 있는 프로젝트도 그렇고, 배포팀이 따로 있고, 
  사용자가 많으면 매주 목요일, 화요일 등 배포일을 정해서 진행한다.  
  또한, 사용자가 적은 새벽시간에 배포를 하는 곳도 있다. 그러다가 배포한 소스 때문에 문제가 발생하면???  
  새벽에 대응을 해야한다. 해결이 잘 안될 시 긴급점검이 들어가는 것이고, 이 긴급공지는 서비스 정지를 이야기 한다.
  
<br/>

#### - 엔진엑스를 이용하여 무중단 배포
- 엔진엑스란(가장 저렴하여 사용하기 쉬워서 사용)
  - 오픈소스이고 웹 서버, 리버스 프록시 등의 기능이 있다. 여기서는 리버스 프록시를 사용하여 진행함.  
    리버스 프록시란 엔진엑스가 **외부의 요청을 받아 백엔드 서버로 요청을 전달** 하는 행위를 말함.  
    즉, 리버스 프록시 서버가 요청을 전달하고, 요청에 대한 처리는 애플리케이션 서버(백엔드)에서 처리
   
  - AWS와 같이 클라우드 인프라가 추구되어 있지 않아도 사용되는 범용적 방법이므로 개인서버, 사내서버에서도  
    동일한 방식으로 구축 가능. 

  - 구조(p.371 참고)
    - 하나의 EC2 또는 리눅스 서버에 **엔진엑스 1대**와 **스프링부트 Jar를 2대**를 사용
      - 엔진엑스는 80(http), 443(https) 포트 할당
      - **스프링부트(Jar)1**은 8081 포트로 실행
      - **스프링부트(Jar)2**는 8082 포트로 실행
      - 엔진엑스 무중단 배포를 3개의 구조로 나누어 보면 아래와 같다
        - 엔진엑스 무중단 배포 1(1.0버전이라고 가정)
          1. 사용자는 서비스 주소로 접속(80혹은 443포트)
          2. 엔진엑스는 사용자의 요청을 받아 현재 연결된 스프링 부트로 요청 전달
             - **스프링 부트1** 즉, 8081 포트로 요청을 전달한다고 가정
          3. **스프링 부트2**는 엔진엑스와 연결된 상태가 아니니 요청받지 못함

        - 엔진엑스 무중단 배포2
          - 1.1 버전으로 신규 배포가 필요하면, 엔진엑스와 연결되지 않는 **스프링 부트2(8082포트)**로 배포
          1. 배포하는 동안에도 서비스는 중단되지 않음. 엔진엑스는 현재 **스프링 부트1**을 바라보고 있기 때문
          2. 배포가 끝나고 정상적으로 스프링 부트2가 구동 중인지 확인
          3. **스프링 부트2**가 정상 구동 중이면 nginx reload 명령어를 통해 8081 대신에 8082 포트를  
             바라보도록 함
          4. nginx reload는 0.1sec 이내에 완료 됨.
          
        - 엔진엑스 무중단 배포3
          - 이후 1.2 버전 신규 배포가 필요하면, 이번에는 **스프링 부트1**로 배포
          1. 현재는 엔진엑스와 연결된 것이 **스프링이 부트2**이다.
          2. **스프링 부트1**의 배포가 끝났다면 엔진엑스가 **스프링 부트1**을 바라보도록 변경하고  
             nginx reload를 실행
          3. 이후 요청부터는 엔진엑스가 **스프링 부트1**로 요청을 전달함 

<br/>

  - EC2에 엔진엑스 설치
    ```shell script
    # 엔진엑스 설치
    $ sudo yum install nginx
    
    # 엔진엑스 실행
    $ sudo service nginx start
    Starting nginx: [ OK ] # 실행 성공 시 메시지
    ```
    
  - 엔진엑스와 스프링 부트 연동
    - 80포트로 애플리케이션에 접속하면 nginx 페이지가 나오는데 엔진엑스가 현재 실행 중인 스프링부트  
      프로젝트를 바라보도록 설정파일 수정하기
      ```shell script
      sudo vim /etc/nginx/nginx.conf
      ```
      ![엔진엑스 설정파일](https://user-images.githubusercontent.com/53487385/74082561-939c3e80-4a9e-11ea-8498-0ecc5385932c.PNG)
      빨간 색 네모 박스를 추가
      ```shell script
      proxy_pass http://localhost:8080; # 엔진엑스로 요청이 오면 http://localhost:8080로 전달
      
      # 실제 요청 데이터를 header의 각 항목에 할당
      # 예) proxy_set_header X-Real-IP $remote_addr 
           -> Request Header의 X-Real-IP에 요청자의 IP를 저장
      proxy_set_header X-Real-IP $remote_addr;
      proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
      proxy_set_header Host $http_host;
      ```
     <br/>
        
    - 설정 완료 후 엔진엑스 재시작
      ```shell script
      sudo service nginx restart
      ``` 
    
    <br/>
    
    - 엔진엑스 재설정
      ```shell script
       # 엔진엑스 설정이 모여 있는 파일에 
       $ sudo vim /etc/nginx/conf.d/service-url.inc
       # 아래 내용 추가하고
       set $service_url http://127.0.0.1:8080;
       
       # 여기서 아래 내용 수정
       $ sudo vim /etc/nginx/nginx.conf
       location / {
               proxy_pass $service_url; # 바로 위에서 한 엔진엑스와 스프링부트 연동에서는 하드코딩 이었음        
       ```
     
    <br/>
    
    - Jar 파일 버전 자동 변경하기
    ```shell script
    # build.gradle에 이렇게 작성(gradle은 Groovy 문법임)
    version '1.0.1-SNAPSHOT-'+new Date().format("yyyyMMddHHmms")
    ```
    
    <br/>
    
    - 배포 완료 후 로그 확인하기
    ```shell script
    # CodeDeploy 로그
    $ tail -f /opt/codedeploy-agent/deployment-root/deployment-logs/codedeploy-agent-deployments.log
    
    # 스프링부트 로그
    $ vim ~/app/step3/nohup.out
    
    # 실제 배포 진행 중인 상황 확인하기
    # real1과 real2가 실행 중인 것을 확인할 수 있고, 서비스는 전혀 중단이 없는 것을 브라우저에서 확인 해보자
    $ ps -ef | grep java
    ```  

#

### - 기타
#### - 무중단 배포 및 배포 자동화에서 의문
- CI에서 테스트 코드 실행은 어디서 되는가?  
  - **travis.yml의 ./gradlew build**가 테스트와 빌드 파일 생성을 함께 하기 때문에 테스트 코드 실패 시 Travis CI에서 실패가  
    발하여 Code Deploy가 안됨.

<br/>

- 현업에서 누구나 push를 하면 위험하지 않을까?  
  - **master 브랜치에 모든 개발자가 권한을 가지지 않도록 구성**하고,  
   PR를 통해 승인이 떨어지면 자동으로 master 브랜치에 push가 되도록 CI환경을 구축

<br/>

- 자동 머지는 어느 코드에서 되는 건가?  
  - PR이 승인되면 Merge가 되도록 Github을 구성해서 자동화 함.

<br/>

- 해당 URL의 역할(순서대로 1번, 2번, 3번이라고 칭하겠음)    
  ![llll](https://user-images.githubusercontent.com/53487385/74737117-84d03b80-5297-11ea-85df-de026bd147a3.PNG)  
  1. 로컬에서 사용  
  2. 
  3.

<br/>

- Nginx 입장에서의 localhost  
  - Nginx 입장에서의 localhost는 개인PC가 아니라 ec2 서버를 말함

