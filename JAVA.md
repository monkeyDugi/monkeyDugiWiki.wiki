# 링크
### [IO : 입출력](https://coding-factory.tistory.com/282)
#

# 목차
### - [인터페이스와 추상클래스의 차이](https://github.com/monkeyDugi/monkeyDugiWiki/wiki/JAVA#%EC%9D%B8%ED%84%B0%ED%8E%98%EC%9D%B4%EC%8A%A4%EC%99%80-%EC%B6%94%EC%83%81%ED%81%B4%EB%9E%98%EC%8A%A4%EC%9D%98-%EC%B0%A8%EC%9D%B4)
### - [람다식](https://github.com/monkeyDugi/monkeyDugiWiki/wiki/JAVA#%EC%8A%A4%ED%8A%B8%EB%A6%BC)
### - [스트림](https://github.com/monkeyDugi/monkeyDugiWiki/wiki/JAVA#%EC%8A%A4%ED%8A%B8%EB%A6%BC)
### - [Optional](https://github.com/monkeyDugi/monkeyDugiWiki/wiki/JAVA#--optional-1)
- [findFirst()와 orElse()](https://github.com/monkeyDugi/monkeyDugiWiki/wiki/JAVA#--findfirst%EC%99%80-orelse)
### - [Enetity에서 Setter](https://github.com/monkeyDugi/monkeyDugiWiki/wiki/JAVA#--enetity%EC%97%90%EC%84%9C-setter-1)
### - [생성자와 Builder 패턴](https://github.com/monkeyDugi/monkeyDugiWiki/wiki/JAVA#--%EC%83%9D%EC%84%B1%EC%9E%90%EC%99%80-builder-%ED%8C%A8%ED%84%B4-1)

#
### 인터페이스와 추상클래스의 차이
- 추상클래스 
  - 반드시 추상메서드를 가지며, 일반 메서드 및 필드를 가질 수 있다. 즉, **로직이 존재할 수 있다.** 
  - 일반 클래스와 다른점은 추상 메서드가 존재하기 때문에 상속을 강제한다.

<br/>

- 인터페이스
  - 반드시 추상메서드를 가지며, 일반 메서드와 필드를 가질 수 없다. 즉, **로직이 존재할 수 없다**.

#

### 람다식
- 람다식 기본 문법
```java
  /**
 * 람다 표현식(인터페이스 기본) : 람다 표현식으로 구현이 가능한 인터페이스는 추상 메서드가 1개 뿐인 인터페이스
 */

interface Lambda {
    void move(String str);
}

// class Car implements Lambda {
//    @Override
//    public void move(String str) {
//        System.out.println();
//    }
// }

class LambdaTest {
    public static void main(String[] args) {
// 1. Car 클래스(구현체)가 필요없기 때문에 익명 클래스임
        // 다른 클래스에서 재사용 할 필요가 없을 때 사용
// 1-1 일반
        Lambda lambda1 = new Lambda(){
            @Override
            public void move(String str) {
                System.out.println(str);
            }
        };      

        lambda1.move("익명객체 :  재사용할 필요가 없을 때 일반");

// 1-2 람다식
        Lambda lambda2 = (str) -> {
            System.out.println(str);
        };
        
        lambda2.move("익명객체 : 재사용할 필요가 없을 때 람다식1");

// 1-3 람다식 인자가 하나면 "()" 필요없음, 실행구문이 한 줄이면 "{}" 필요없음
        Lambda lambda3 = str -> System.out.println(str);

        lambda3.move("익명객체 : 재사용할 필요가 없을 때 람다식2");

}
```

<br/>

- @FunctionalInterface(함수형 인터페이스)
```java
/**
 * 람다 표현식(인터페이스 기본) : 람다 표현식으로 구현이 가능한 인터페이스는 추상 메서드가 1개 뿐인 인터페이스
 * @FunctionalInterface(함수형 인터페이스)
 * - 구현해야 될 추상 메서드가 오직 1개인 인터페이스를 구현한 것, 2개 이상이면 에러
 * - 람다 표현식을 사용하는 것을 모르고 다른 사람이 인터페이스의 추상 메서드를 추가하면 안되기 때문에 그것을 방지하기 위함
 * - 함수형 인터페이스에는 Consumer<T> 등이 있는데 오직 람다식 사용만을 위해 만들어진 클래스
 */

@FunctionalInterface // 오직 1개의 추상메서드만 가질 수 있음.
interface Lambda {
    void move(String str);
    // void move1(); // 두 번째 추상 메서드니까 에러
}

class LambdaTest {
    public static void main(String[] args) {
// 1. 익명객체 사용 시 상태가 존재 할 수 있다.
        Lambda lambda1 = new Lambda(){
            private int a = 1;
            @Override
            public void move(String str) {
                System.out.println(str + a);
            }
        };      

        lambda1.move("익명객체로 필드값 사용가능");

// 2. 바로 메서드를 구현하기 때문에 상태를 가질 수 없다.
        Lambda lambda2 = (str) -> {
            // private int a = 1; // 에러

            System.out.println(str);
        };
    }
}
```

#

### 스트림
- 스트림 기본 문법
```java
/**
 * Collection, Array 등 저장요소를 하나 씩 참조하며 함수형 인터페이스(람다식)를 적용하며 반복적으로 처리
 */

import java.util.Arrays;
import java.util.List;
import java.util.stream.Stream;

@FunctionalInterface // 오직 1개의 추상메서드만 가질 수 있음.
interface Lambda {
    void move(String str);
    // void move1(); // 두 번째 추상 메서드니까 에러
}

class StreamTest {
    public static void main(String[] args) {
        List<String> names = Arrays.asList("duk", "drill", "fire", "yellow");
        // 1. 기존방식
        long count = 0;

        for(String name : names) {
            if(name.contains("d")) {
                count++;
            }
        }

        System.out.println("기존 : " + count);

        // 2. 스트림 방식 : 가독성 향상
        count = 0;
        // count = names.stream().filter(x -> x.contains(x)).count();
        count = names.stream().filter(x -> x.contains("d")).count();

        System.out.println("스트림 : " + count);

        // 3. 스트림 직접 생성
        count = 0;
        Stream<String> list = Stream.of("duk", "drill", "fire", "yellow");
        count = list.filter(x -> x.contains("l")).count();

        System.out.println("스트림 직접 생성 : " + count);
    }
}
```

<br/>

- 연산자
```java
/**
 * Collection, Array 등 저장요소를 하나 씩 참조하며 함수형 인터페이스(람다식)를 적용하며 반복적으로 처리
 * - 사용법 : Collection같은객체집합.스트림생성().중개연산().최종연산();
 * - .으로 계속 연계하는 것을 파이프라인 이라고 함.
 */

import java.util.Arrays;
import java.util.List;
import java.util.stream.Stream;

class StreamTest {
    public static void main(String[] args) {
        // 중개연산자 : Filter
        List<String> names = Arrays.asList("duk", "drill", "fire", "yellow");
        Stream<String> st = names.stream().filter(x -> x.contains("l")); // 해당 스트림 반환
        // names.stream().filter(x -> x.contains("l")).forEach(x -> System.out.println(x));

        // map : 스트림의 각 요소 연산
        List<String> names1 = Arrays.asList("duk", "drill", "fire", "yellow");
        names1.stream().map((x) -> { return x.concat("s"); }).forEach(x -> System.out.println(x));

        // 최종연산자
        long sum = Arrays.stream(new int[] {1, 2, 3, 4, 5, 6, 7, 8, 9, 10})
                        .filter(x -> x < 10)
                        .sum();
        
        System.out.println(sum);
    }
}
```

<br/>

- Collection vs Stream
```java

/**
 * Collection, Array 등 저장요소를 하나 씩 참조하며 함수형 인터페이스(람다식)를 적용하며 반복적으로 처리
 * Collection vs Stream
 * 
 * Collection
 * - 자료구조의 구현체로 데이터를 넣고, 빼고 하는 것. 직접 연산을 해주어야 함.
 * 
 * Stream
 * - 자료구조를 다루는 역할로 데이터를 넣고, 빼고 하는 것이 불가능, 연산을 지원함.
 */

import java.util.ArrayList;
import java.util.Arrays;
import java.util.List;
import java.util.stream.Collectors;
import java.util.stream.Stream;

class StreamTest {
    public static void main(String[] args) {
        // Collection
        List<Integer> nums = Arrays.asList(1, 2, 3, 4, 5);
        List<Integer> resultNum = new ArrayList<>();

        for(int num : nums) {
            if(num % 2 == 0) {
                resultNum.add(num);
            }
        }

        System.out.println("Collectioin : " + resultNum);

        // Stream
        // interate : 초기값과 해당 값을 다루는 람다를 이용해서 스트림에 들어갈 요소를 만듬
        List<Integer> list = Stream.iterate(1, n -> n + 1)
                                    .limit(5) // [1, 2, 3, 4, 5]
                                    .filter(x -> x % 2 == 0)
                                    .collect(Collectors.toList());

        System.out.println("Stream : " + list);
    }
}
```

#

### - Optional
#### - findFirst()와 orElse()
```java
import java.util.Arrays;
import java.util.List;

class LambdaTest {
    public static void main(String[] args) {
        List<String> singers = Arrays.asList("김범수", "박효신", "김연우");

        // filter값이 있으면 가장 첫 번빼 값을 가져와서 리턴
        // 값이 없으면 orElse 리턴
        String result = singers.stream()                    // Stream<T>
                            // .filter(x -> x.contains("김"))  // Stream<T> // "김범수" 출력
                            .filter(x -> x.contains("ss"))  // Stream<T>   // "없음" 출력
                            .findFirst()                    // Optional<T>
                            .orElse("없음");                // Optional<T>

        System.out.println(result);
    }
}
```

#

### - Enetity에서 Setter
- Entity에서 Setter는 사용하지 않는다. 언제 어디서 사용되는 것인지 불분명 해지기 때문이다.
- Entity 변경이 필요하면 메서드를 만들어 사용하자
```java
// 잘못된 예
public class Order {
    public void setStatus(boolean status) {
        this.status = status;
    }   
}

public void 주문서비스의_취소이벤트() {
    order.setStatus(false);
}

// 옳은 예
public class Order {
    public void cancelOrder() {
        this.status = false;
    }   
}

public void 주문서비스의_취소이벤트() {
    order.cancelOrder();
}
```

#

### - 생성자와 Builder 패턴
- 생성자는 setter와 마찬가지로 목적을 파악하기 어렵기 때문에 Builder 패턴으로 명확하게 표현한다.
```java
// 잘못된 예
// 생성자 호출 시 new Exapmle(b, a)로 해도 맞는지 틀린지 돌려보기 전 까지는 알 수가 없다.
public Example(Sring a, STring b) {
    this.a = a;
    this.b = b;
}

// Builder 패턴 : 명확함
Example.builder())
       .a(a)
       .b(b)
       .build();

```
