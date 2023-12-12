프로젝트 참여 경험은 많지 않지만 다른 사람들이 엔티티 클래스에 위와 같이 애노테이션을 설정한 것을 몇 번 보았고, 나는 실질적인 의미에 대해 별 생각이 없었다.
  
스프링 부트 프로젝트에서 Post 엔티티 클래스를 아래와 같이 생성했었다(고 기억한다).
  
```java
// (1)

@Getter
@NoArgsConstructor
@AllArgsConstructor
@Builder
@Entity
public class Post {

    private int a;
    private String b;
    private int c;
}
```
  
참고로 Post 객체를 생성하기 위해 반드시 필요한 필드는 int a, String b이다. c가 없어도 Post 객체는 생성할 수 있다.
  
그런데 팀원에 의해 수정을 거친 후 현재는 아래와 같이 바뀌었다. (이 글과 직접 관련 없는 부분의 코드는 과감히 생략했으니 이해를 바라며~)
  
```java
// (2)

@Getter
@NoArgsConstructor(access = AccessLevel.PROTECTED)
@Entity
public class Post {

    private int a;
    private String b;
    private int c;

    @Builder
    public Post (int a, String b) {
	this.a = a;
	this.b = b;
    }
}
```
  
'@NoArgsConstructor'에 '(access = AccessLevel.PROTECTED)'라는 속성을 주어서 해당 클래스 및 해당 클래스가 속해있는 패키지 내부에서는 접근이 가능하지만 / 다른 패키지에서는 접근할 수 없도로 제어한다. 그러면 기본 생성자가 생성되는 것을 막을 수 있다.
  
또한 클래스 내부에서 @Builder 통해 원하는 필드로만 생성자를 만들 수 있다. 예를 들어, Post 객체 생성에 필드 b, c만 필요한 경우는 아래와 같이 작성하면 된다.
  
```java
    @Builder
    public Post (String b, int c) {
	this.b = b;
	this.c = c;
    }
```
  
[궁금한 점 1] '@NoArgsConstructor(access = AccessLevel.PROTECTED)'와 '@Builder'를 클래스 위에 선언한다면? 에러 발생!
  
```java
@Getter
@NoArgsConstructor(access = AccessLevel.PROTECTED)
@Entity
public class Post {

    private int a;
    private String b;
    private int c;

    @Builder
    public Post (int a, String b) {
	this.a = a;
	this.b = b;
    }
}
```
  
클래스 위에 @Builder를 붙이는 것은 @AllArgsConstructor(access = AccessLevel.PACKAGE)에 @Builder를 적용한 것과 같은데, 이것은 생성자를 명시하지 않는 경우에만 사용이 가능하다. 
  
이걸 외워서 적용시키는 것보다는 클래스 위에 @NoArgsConstructor(access = AccessLevel.PROTECTED), 클래스 내부에 @Builder를 사용한다고 알아두자. (널리 사용된다)
  
  
[궁금한 점 2] 만약 Post 객체 생성에 필드 a, b, c 모두 다 필요하다면? @AllArgsConstructor + @Builder 를 아래와 같이 사용하면 된다
  
```java
@Getter
@AllArgsConstructor
@Builder
@Entity
public class Post {

    private int a;
    private String b;
    private int c;
}
```
  
  
  
[참고한 사이트]
  
https://cobbybb.tistory.com/14
  
https://oh-sh-2134.tistory.com/107
  
https://velog.io/@kevin_/%EB%82%B4%EA%B0%80-NoargsConstructor-access-AccessLevel.PROTECTED%EB%A5%BC-%EC%99%9C-%EC%9E%91%EC%84%B1%ED%96%88%EC%9D%84%EA%B9%8C)](https://velog.io/@kevin_/%EB%82%B4%EA%B0%80-NoargsConstructor-access-AccessLevel.PROTECTED%EB%A5%BC-%EC%99%9C-%EC%9E%91%EC%84%B1%ED%96%88%EC%9D%84%EA%B9%8C
  
https://wooktae.tistory.com/34
  