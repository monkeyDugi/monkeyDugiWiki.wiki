# 목차
### - [에러](https://github.com/monkeyDugi/monkeyDugiWiki/wiki/springboot2-webservice-webservice-%EC%9D%B4%EC%8A%88#%EC%97%90%EB%9F%AC)
- [@RequiredArgsConstructor 에러](https://github.com/monkeyDugi/monkeyDugiWiki/wiki/springboot2-webservice-webservice-%EC%9D%B4%EC%8A%88#--requiredargsconstructor-%EC%97%90%EB%9F%AC)

### - [setter는 지양한다](https://github.com/monkeyDugi/monkeyDugiWiki/wiki/springboot2-webservice-webservice-%EC%9D%B4%EC%8A%88#setter%EB%8A%94-%EC%A7%80%EC%96%91%ED%95%9C%EB%8B%A4)
### - [생성자 보다 Builder를 지향한다](https://github.com/monkeyDugi/monkeyDugiWiki/wiki/springboot2-webservice-webservice-%EC%9D%B4%EC%8A%88#%EC%83%9D%EC%84%B1%EC%9E%90-%EB%B3%B4%EB%8B%A4-builder%EB%A5%BC-%EC%A7%80%ED%96%A5%ED%95%9C%EB%8B%A4)

### - [domain패키지]()
### - [application.properties]()
- [쿼리로그 보기 설정]()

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

