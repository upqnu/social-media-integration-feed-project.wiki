## QueryDSL을 활용한 게시물 검색 기능 구현  (with pagination + sort)
  
내가 구현한 게시물 domain 관련 API 중에서, 게시물 목록 API에서는 모든 목록을 보여주는 것보다는 해시태그를 검색했을 때 조건에 맞게 검색결과를 보여주는 것이 더 중요했다.
  
그 조건이란

- 검색어를 입력하면 → 정확히 일치하는 값을 가진 SNS피드만 검색하는 것
    - 검색 기준은 sns의 `title` , `content`, 또는 `title,content`  전부가 된다
  
- 전체 조회이든, 검색 결과이든 pagination을 적용하는 것
    - 페이지 당 게시물 갯수를 지정해야 한다
  
- 전체 조회목록이든, 검색결과이든 정렬해서 보여줄 것
    - `created_at`,`updated_at`,`like_count`,`share_count`,`view_count` 가 사용 가능
    - `오름차순` , `내림차순` 모두 가능하게 구현
  
검색을 어떻게 구현할 지 감이 오지는 않았지만 프로젝트 팀에서 QueryDSL을 활용할 예정이었고 나도 그동안 사용해보지 않았기 때문에 조금이라도 QueryDSL을 이용해본다는 생각으로 코드를 짜 보기로 했다. 

---

- 일단 Controller 부터 시작해보자.
    
    ```java
    // ...
    
    @RequiredArgsConstructor
    @RequestMapping("/posts")
    @RestController
    public class PostController {
    
        private final PostReadService postReadService;
        // ...
    
        @GetMapping
        public ResponseEntity<Page<Post>> getPosts(
                @RequestParam(required = false) String hashtag,
                @RequestParam(defaultValue = "0") int page,
                @RequestParam(defaultValue = "5") int page_count,
                @RequestParam(defaultValue = "createdAt") String sortBy,
                @RequestParam(defaultValue = "desc") String sortOrder
        ) {
            Page<Post> postsList = postReadService.getPosts(hashtag, page, page_count, sortBy, sortOrder);
    
            return ResponseEntity.ok(postsList);
        }
    
    // ...
    ```
    
  
PostController의 getPosts 메서드에서 핵심 로직의 구현은 PostService에 넘겨주는데, 파라미터로 넘어가는 값들에 대해서는 한 번 짚어보자.
  
- `hashtag` ; 검색어 (검색어가 입력되지 않는다면 사용자의 모든 post를 조회할 수 있음)  
- `page` ; pagination 적용 시, page를 나타낸다. 0페이지부터 시작하는 것을 설정.  
- `page_count` ; pagination 적용 시, 검색결과 5개가 한 페이지가 되도록 설정.  
- `sortBy` ; 정렬할 필드를 나타내는 요청 파라미터로, 기본값은 **`createdAt`**으로 설정  
- `sortOrder` ; 정렬 순서를 나타내는 요청 파라미터로, 기본값은 **`desc`**으로 설정  
  
- `sortBy` , `sortOrder`  를 위와 같이 설정하면 최신생성순이 된다.
  
---
  
- 이제 Service에서 queryDSL을 사용한 getPosts 메서드를 구현해보자.
    
    ```java
    // ...
    @RequiredArgsConstructor
    @Service
    public class PostReadService {
    
        private final EntityManager entityManager; // (1)
        private final PostRepository postRepository;
    
        @Transactional
        public Page<Post> getPosts(String hashtag, int page, int page_count, String sortBy, String sortOrder) {
    
            QPost qPost = post; // (2)
            BooleanBuilder builder = new BooleanBuilder(); // (3)
    
    				// (4)
            if (hashtag != null && !hashtag.isEmpty()) {
                builder.and(qPost.content.toLowerCase().containsIgnoreCase("#" + hashtag.toLowerCase()));
            }
    
    				// (5)
            Sort.Direction direction = Sort.Direction.fromString(sortOrder);
            Sort sort = Sort.by(direction, sortBy);
            Pageable pageable = PageRequest.of(page, page_count, sort);
    
            JPAQuery<Post> query = new JPAQuery<>(entityManager); // (6)
    
    				// (7)
            query.from(qPost)
                    .where(builder)
                    .select(qPost);
    
            List<Post> results = query.fetch(); // (8)
    
            int startIndex = (int) pageable.getOffset();
            int endIndex = Math.min((startIndex + pageable.getPageSize()), results.size());
    
            if (startIndex > results.size() || startIndex < 0) {
                return new PageImpl<>(Collections.emptyList(), pageable, 0);
            }
    
            Page<Post> pageResults = new PageImpl<>(results.subList(startIndex, endIndex), pageable, results.size());
            return pageResults;
        }
    
    // ...
    ```
    
  
위 Service 코드에서 주석으로 표시한 1~8의 기능을 간단히 살펴보면 아래와 같다.
  
1. `EntityManager`는 JPA를 사용해 데이터베이스와 상호작용하는데 필요한 인터페이스로, Querydsl에서는 JPAQuery를 생성할 때 사용  
2. **`QPost qPost`** 객체를 생성하고 **`post`** 엔터티에 대한 Querydsl 쿼리를 작성할 때 사용 (Q클래스는 엔티티에 대한 Querydsl 쿼리를 작성할 때 필요한 메타 모델 클래스)  
3. **`BooleanBuilder`** 객체를 생성하여 동적으로 조건을 추가할 수 있도록 함 (BooleanBuilder는 Querydsl에서 동적 쿼리를 작성할 때 사용하는 빌더 클래스)  
4. hashtag이 null이 아니고 비어 있지 않은 경우 - 즉, 검색어가 입력되어 검색한 경우, (BooleanBuilder 타입의) `builder`에 qPost.content 필드에 대한 조건을 추가  
    - post의 content 필드를 소문자로 변환한 후, "#"와 사용자가 입력한 hashtag가 포함되어 있는지 검사하는 조건. 이 조건이 참이면, 해당 post는 선택.  
5. Sort로 시작하는 3개의 라인은 페이지네이션과 정렬을 위한 객체들을 생성  
    - direction은 정렬 순서를 설정 / sort 객체는 정렬 필드와 순서를 조합 / pageable 객체는 페이지 및 페이지 크기와 정렬 정보를 결합  
6. Querydsl을 사용하여 JPA 쿼리를 생성하기 위한 `query` 객체를 초기화  
7. Querydsl 쿼리를 작성하는 코드. Querydsl에서 `from`, `where`, `select`는 SQL의 동일한 키워드와 같은 역할을 함.  
    - `from(qPost)`는 쿼리의 대상이 되는 테이블을 지정  
    - `where(builder)`는 쿼리의 조건을 지정하며, 이전에 작성한 BooleanBuilder의 조건을 사용  
    - `select(qPost)`는 쿼리의 결과로 반환할 엔티티를 지정. 여기에서는 쿼리의 대상이 쿼리의 결과로 반환할 엔티티는 동일함.  
8. 쿼리를 실행하고 결과를 `results`에 저장  
  
이렇게 구현을 완료할 수 있었다.
  
---
  
만약 queryDSL을 사용하지 않고 구현한다면 아래와 같을 것이다.
  
```java
@Service
public class PostService {

// ...

    public Page<Post> getPosts(String hashtag, int page, int page_count, String sortBy, String sortOrder) {
        Sort.Direction direction = Sort.Direction.fromString(sortOrder);
        Sort sort = Sort.by(direction, sortBy);
        Pageable pageable = PageRequest.of(page, page_count, sort);

        String formattedHashtag = (hashtag != null && !hashtag.isEmpty()) ? hashtag.toLowerCase() : "";

				// (1)
        List<Post> results = postRepository.findByContentContainingHashtag(formattedHashtag);

        int startIndex = (int) pageable.getOffset();
        int endIndex = Math.min((startIndex + pageable.getPageSize()), results.size());

        if (startIndex > results.size() || startIndex < 0) {
            return new PageImpl<>(Collections.emptyList(), pageable, 0);
        }

        return new PageImpl<>(results.subList(startIndex, endIndex), pageable, results.size());
    }
```
  
위 (1)에서 검색결과를 DB에서 가져오기 위해서 postRepository.findByContentContainingHashtag를 사용하였다.
  
```java
public interface PostRepository extends JpaRepository<Post, Long>, QuerydslPredicateExecutor<Post> {

    @Query("SELECT p FROM Post p WHERE lower(p.content) LIKE :hashtag")
    List<Post> findByContentContainingHashtag(@Param("hashtag") String hashtag);
}
```
  
@Query 부분은 **`Post` 엔티티의 모든 인스턴스를 검색해서 → `Post` 엔티티의 `content` 필드를 소문자로 변환 후 → `:hashtag` 파라미터를 포함하는 모든 포스트를 검색하도록 지정하는 것이다.**
  
**메서드의 파라미터를 JPQL 쿼리의 파라미터로 바인딩하는데 사용되는 `@Param` 애노테이션을 이용하여 :hashtag를 파라미터로 바인딩 후,** findByContentContainingHashtag를 통해 검색어로 입력된 hashtag를 포함하는 모든 post의 content를 List<Post> 타입으로 반환시킨다.
  
---
  
앞으로 querydsl을 더 공부하고 실제로 사용해야겠지만, 이번 프로젝트에서 내가 작성해야 하는 부분에서는 이 정도까지 적용하였다. 마지막으로 `@Query`를 사용하는 방식과 QueryDSL을 사용하는 방식의 장단점을 정리해보겠다.
  
- `@Query`를 사용  
    - 장점 : 직관적이고 간단한 쿼리를 빠르게 작성할 수 있다. 특히 SQL에 익숙하다면 더쉽게 접근할 수 있다.  
    - 단점 : 복잡한 쿼리를 작성하거나 동적 쿼리를 작성하기 어렵다. 또한, 쿼리에 오류가 있을 경우 컴파일 시점에서 잡아내지 못하고, 실행 시점에서 오류를 발견하게 된다.  
  
- QueryDSL을 사용  
    - 장점 : 복잡한 쿼리와 동적 쿼리를 쉽게 작성할 수 있다. 타입 안전성을 제공하여 컴파일 시점에서 쿼리 오류를 잡아낼 수 있다.  
    - 단점 : 사용법이 복잡하고, 초기 설정이 필요하다. SQL에 익숙하더라도 학습에 시간이 걸린다.  
  