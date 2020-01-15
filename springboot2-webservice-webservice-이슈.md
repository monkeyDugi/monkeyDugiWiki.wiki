# 목차
### - [에러](https://github.com/monkeyDugi/monkeyDugiWiki/wiki/springboot2-webservice-webservice-%EC%9D%B4%EC%8A%88#%EC%97%90%EB%9F%AC)
- [@RequiredArgsConstructor 에러](https://github.com/monkeyDugi/monkeyDugiWiki/wiki/springboot2-webservice-webservice-%EC%9D%B4%EC%8A%88#--requiredargsconstructor-%EC%97%90%EB%9F%AC)

### - [setter는 지양한다](https://github.com/monkeyDugi/monkeyDugiWiki/wiki/springboot2-webservice-webservice-%EC%9D%B4%EC%8A%88#setter%EB%8A%94-%EC%A7%80%EC%96%91%ED%95%9C%EB%8B%A4)
### - [생성자 보다 Builder를 지향한다](https://github.com/monkeyDugi/monkeyDugiWiki/wiki/springboot2-webservice-webservice-%EC%9D%B4%EC%8A%88#%EC%83%9D%EC%84%B1%EC%9E%90-%EB%B3%B4%EB%8B%A4-builder%EB%A5%BC-%EC%A7%80%ED%96%A5%ED%95%9C%EB%8B%A4)

### - [domain패키지](https://github.com/monkeyDugi/monkeyDugiWiki/wiki/springboot2-webservice-webservice-%EC%9D%B4%EC%8A%88#domain-%ED%8C%A8%ED%82%A4%EC%A7%80)
### - [application.properties](https://github.com/monkeyDugi/monkeyDugiWiki/wiki/springboot2-webservice-webservice-%EC%9D%B4%EC%8A%88#applicationproperties-%EC%84%A4%EC%A0%95)
- [쿼리로그 보기 설정](https://github.com/monkeyDugi/monkeyDugiWiki/wiki/springboot2-webservice-webservice-%EC%9D%B4%EC%8A%88#applicationproperties-%EC%84%A4%EC%A0%95)

### - [등록/수정/조회 API 만들기]()
- [API를 만들기 위해서는 총 3개의 클래스가 필요하다]()
- [로직 처리는 어디서 할까?]()
- [Dto와 Entity 클래스]()

### - [스프링부트 관련]()
- [TestRestTemplate]()
- [HttpEntity란]()
- [영속성 컨텍스트]()
#

### 에러
####   - @RequiredArgsConstructor 에러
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
    $ gradlew wrapper --gradle-version 4.10.2
    ```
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

### - 스프링부트 관련
#### - TestRestTemplate란
- @WebMvcTest의 경우 JPA기능이 작동하지 않기 때문에 사용하며, 스프링3.x부터 지원
```
TestRestTemplate(org.springframework.boot.test.web.client.TestRestTemplate)
```
![1](https://user-images.githubusercontent.com/53487385/72347197-eb06f300-371a-11ea-8952-6909c27fbc1f.PNG)

<br/>

#### - HttpEntity란

1. HttpEntity는 Http 프로토콜 통신의 header, body정보를 저장할 수 있다.
2. 이를 상속받은 클래스로 ResponseEntity, RequestEntity가 있다.
3. 즉, 저장하는 것이 request이면 ReqeustEntity, response이면 ResoponseEntity가 관리 하게 된다.
[공문참고](https://docs.spring.io/spring/docs/current/javadoc-api/org/springframework/http/HttpEntity.html)

