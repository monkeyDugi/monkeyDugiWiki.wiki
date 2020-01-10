# 목차
### - [에러]()
- [@RequiredArgsConstructor 에러](https://github.com/monkeyDugi/monkeyDugiWiki/wiki/springboot2-webservice-%EC%9D%B4%EC%8A%88-%ED%95%B4%EA%B2%B0#--requiredargsconstructor-%EC%97%90%EB%9F%AC)

#
###   - @RequiredArgsConstructor 에러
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