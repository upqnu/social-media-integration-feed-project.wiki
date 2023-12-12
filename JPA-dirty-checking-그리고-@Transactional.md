## JPA dirty checking
 … 이게 무슨 개념인지 설명을 들으면 “난 누군가 또 여긴 어딘가…” 상태가 되고 했다. 이번 기회에 정리해보고 싶다. 시작해보자.

대부분의 ORM들은 CRUD를 지원한다. JPA에서는 find(조회), persist(저장), remove(삭제)가 있지만 변경(Update)에 대한 메소드가 존재하지 않는다. 분명 이유가 있겠지?
![](https://github.com/upqnu/prgmm0/assets/101033614/d429237c-e2ba-4e54-983f-fa33adae58aa)
  
  
JPA에서는 `Dirty Checking`을 통해 이를 처리하기 때문. Dirty Checking이란? 엔티티 매니저가 변경이 발생한 엔티티를 자동 감지하여 데이터베이스에 반영하는 것.
  
  
```java
@Transactional
public void update(Long id, String name) {
    Member member = memberRepository.findOne(id);
    member.setName(name);
}
```
위 코드는 Service에서 member의 id를 받아 name을 수정하는 메서드이다. member에서 setName()으로 name을 수정하기만 했을 뿐, save()메서드 등을 통해 저장하는 부분은 구현하지 않았다. 그런데 API를 실행했을 때, findOne()메서드로 member를 찾은 후, 자동으로 update쿼리를 날리고 있음을 확인할 수 있다.

Dirty Checking을 조금 더 자세히 설명한다면

- 영속성 컨테이너가 관리하는 엔티티의 상태를 감지해서, 변경된 부분이 있다면 자동으로 트랜잭션이 끝나는 시점에 데이터베이스에 반영하는 기능
- 여기서 말하는 dirty는 “엔티티 데이터의 변경된 부분”을 뜻하며 dirty checking은 변경된 부분을 감지한다는 의미

나는 이걸 정확히 알지 못하고 data update 메서드를 작성 후, repository.save를 또 작성했던 것이었다.
  
  
```java
@Transactional
public Post getPostById(Long postId) {
    Post post = postRepository.findById(postId)
            .orElseThrow(() -> new EntityNotFoundException("게시물을 찾을 수 없습니다."));

    post.incrementViewCount();
    // Post updatedPost = postRepository.save(post); // 이 부분 필요없다. JPA가 dirty하게 check해주니까

    return updatedPost;
}
```
  
[그렇다면 @Transactional 은 어떤 원리로 Dirty Checking 을 진행하는가?]

- @Transactional 은 트랜잭션의 시작과 종료 지점을 구분하는 트랜잭션 경계를 선언할 때 사용된다. @Transactional이 붙은 메서드가 호출되면 JPA 는 새로운 트랜잭션을 생성하여 영속성 컨텍스트와 연결시킨다.
- 트랜잭션의 종료지점은 해당 트랜잭션이 commit 되는 시점으로도 볼 수 있는데, 이 커밋 시점에 영속성 컨텍스트는 트랜잭션 쓰기 작업에 해당되는 Query를 생성한다. 즉 해당 트랜잭션 내부에서 영속성 컨텍스트가 엔티티의 변화를 감지하면 수정사항에 맞는 Query 문을 생성한다.
- **여기서 중요한 점은 영속성 컨텍스트가 모든 엔티티의 변화를 감지(Dirty Checking)하지 않는다는 점이다.**
    - 그럼 어떤 엔티티의 변화만 감지하는 것일까? 바로 영속성 컨텍스트가 관리하는 엔티티, 즉 영속 상태의 엔티티만 Dirty Checking 의 대상이 된다. 엔티티에겐 4가지 상태(비영속, 삭제, 영속, 준영속)가 있고, 영속 상태의 엔티티란 쉽게 말해 DB에 저장되어 있는 데이터라 할 수 있다.
- 주의해야 할 것 ; @Transactional 외부에서 주입된 엔티티는 현재 메서드의 영속성 컨텍스트와 관련없는 엔티티이어서 dirty checking 되지 않음. (자세한 것은 https://junior-datalist.tistory.com/349 참고하였다)


### JPA dirty checking에 대해 조금 더 정리해보았다.

- 데이터베이스에 변경 데이터를 저장하는 시점
    - 1) Transaction commit 시점
    - 2) EntityManager flush 시점
    - 3) JPQL 사용 시점

- dirty checking이 일어나는 환경은 아래 두 가지 조건이 충족되어야 한다.
    - 영속 상태(Managed) 안에 있는 엔티티인 경우
    - Transaction 안에서 엔티티를 변경하는 경우

- Transaction은 두 가지 방식으로 사용할 수 있다.
    - Service Layer에서 @Transactional을 사용하는 경우
    - EntityTransaction을 이용해서 트랜잭션을 범위를 지정하고 사용하는 경우

- dirty checking에서 “변화가 있다”의 기준은 최초 조회 상태
    - JPA에서는 엔티티를 조회하면 해당 엔티티의 조회 상태 그대로 스냅샷을 만들어 놓는다.
    - 그리고 트랜잭션이 끝나는 시점에는 이 스냅샷과 비교해서 다른점이 있다면 Update Query를 데이터베이스로 전달.
    - 당연히 이런 상태 변경 검사의 대상은 영속성 컨텍스트가 관리하는 엔티티에만 적용.
    - 준영속/비영속 상태의 엔티티는 Dirty Checking 대상에 포함되지 않는다. 값을 변경해도 데이터베이스에 반영되지 않는다.
        - detach된 엔티티 (준영속)
        - DB에 반영되기 전 처음 생성된 엔티티 (비영속)

- `@DynamicUpdate`
    - Dirty Checking으로 생성되는 update 쿼리는 기본적으로 모든 필드를 업데이트.
    - JPA에서 변경된 필드만 Update하지 않고 모든 필드를 변경하는 쿼리를 생성하는 이유는,
        - 모든 필드를 Update 쿼리로 만들면 수정 쿼리가 항상 동일하게 생성되므로 미리 쿼리를 생성하여 재사용이 가능하기 때문.
        - 또한 데이터 베이스는 동일한 쿼리를 전달받으면 한번 파싱된 쿼리를 재사용할 수 있다.
    - 하지만 필드가 많은 경우에는 전체 필드 Update 쿼리가 부담이 될 수 있다.
    - 이런 경우엔 엔티티의 최상단에 `@DynamicUpdate`를 추가하여 변경 필드만 반영되도록 할 수 있다.

[참고한 자료]  
https://everydayyy.tistory.com/157

https://velog.io/@chiyongs/JPA-JPA%EC%9D%98-UPDATE%EB%B0%A9%EC%8B%9D%EA%B3%BC-Dirty-Checking)](https://velog.io/@chiyongs/JPA-JPA%EC%9D%98-UPDATE%EB%B0%A9%EC%8B%9D%EA%B3%BC-Dirty-Checking

https://velog.io/@_koiil/JPA-%EB%8D%94%ED%8B%B0-%EC%B2%B4%ED%82%B9-Dirty-Checking)](https://velog.io/@_koiil/JPA-%EB%8D%94%ED%8B%B0-%EC%B2%B4%ED%82%B9-Dirty-Checking

https://interconnection.tistory.com/121

https://junior-datalist.tistory.com/349

https://jojoldu.tistory.com/415