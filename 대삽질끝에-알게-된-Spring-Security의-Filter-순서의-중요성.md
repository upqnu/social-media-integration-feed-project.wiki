## JWT String argument cannot be null or empty. 에러 및 원인 추정 중 알게 된… 그런 중요성이다…
  
### Story 1
  
우선 JWT 사용을 위해 - 토큰을 검증하여 인증 정보를 설정하는 JwtTokenAuthenticationFilter를 아래와 같이 작성하였다.
  
```java
import jakarta.servlet.FilterChain;
import jakarta.servlet.ServletException;
import jakarta.servlet.http.HttpServletRequest;
import jakarta.servlet.http.HttpServletResponse;
import lombok.RequiredArgsConstructor;
import org.springframework.security.core.Authentication;
import org.springframework.security.core.context.SecurityContextHolder;
import org.springframework.web.filter.OncePerRequestFilter;

import java.io.IOException;
import java.util.Arrays;
import java.util.List;

@RequiredArgsConstructor
public class JwtTokenAuthenticationFilter extends OncePerRequestFilter {

    private final JwtTokenProvider jwtTokenProvider;
    public final static String HEADER_AUTHOR = "Authorization"; // JWT는 HTTP 요청의 Authorization 헤더에 포함
    public final static String TOKEN_PREFIX = "Bearer "; //JWT 토큰은 "Bearer"라는 프리픽스와 함께 전송

    /**
     * HTTP 요청을 필터링하고 토큰을 검증하여 인증 정보를 설정
     * @param request
     * @param response
     * @param filterChain
     */
    @Override
    protected void doFilterInternal(HttpServletRequest request, HttpServletResponse response, FilterChain filterChain) throws  ServletException, IOException {

        // (1) 토큰이 필요하지 않은 API URI의 배열 구성
        List<String> uriListWithoutToken = Arrays.asList(
            "/swagger-ui/**", "/h2-console/**", "/api/clients/sign-up", "/api/clients/sign-in"
        );

        // (2) 토큰이 필요하지 않은 URI들은 JWT 관련 로직을 거치지 않고 다음 필터로 이동
        if (uriListWithoutToken.contains(request.getRequestURI())) {
            filterChain.doFilter(request, response);
            return;
        }

        // 요청 헤터의 AUTHORIZATION 키 값 조회
        String authorizationHeader = request.getHeader(HEADER_AUTHOR);

        if (authorizationHeader != null && !authorizationHeader.equalsIgnoreCase("")) {
            // 가져온 값에서 TOKEN_PREFIX "Bearer "를 제거한 실제 토큰값
            String token = getAccessToken(authorizationHeader);

            if (jwtTokenProvider.validToken(token)) {
                Authentication authentication = jwtTokenProvider.getAuthentication(token);
                SecurityContextHolder.getContext().setAuthentication(authentication);
            }
        }

        filterChain.doFilter(request, response);
    }

    /**
     * Request Header의 인증 토큰을 확인하여 TOKEN_PREFIX 제거하고 토큰 반환
     * @param authorizationHeader
     */
    private String getAccessToken(String authorizationHeader) {
        if (authorizationHeader != null && authorizationHeader.startsWith(TOKEN_PREFIX)) {
            return authorizationHeader.substring(TOKEN_PREFIX.length());
        }

        return null;
    }
}
```
  
코드의 주석 중에 (1), (2)번 부분은 위 필터를 최초 작성할 때는 존재하지 않았었다.
  
SecurityConfig, JwtTokenProvider 및 위 JwtTokenAuthenticationFilter를 생성한 후, 다른 팀원분이 작성한 회원 가입, 회원정보 수정, 회원 조회 기능에 이상이 없는지 postman으로 테스트하였다.
  
엇! 그런데 postman으로 진행한 테스트가 모두 실패했다. 에러 메시지도 아래와 같이 동일하게 출력되었다.
  
```java
ERROR 83060 --- [nio-8080-exec-7] o.a.c.c.C.[.[.[/].[dispatcherServlet]    : 
Servlet.service() for servlet [dispatcherServlet] in context with path [] threw exception

java.lang.IllegalArgumentException: JWT String argument cannot be null or empty.
```
  
에러메시지의 진짜 의미를 잘 이해하지 못했다. 이것을 해결하기 위해 엄청난 시간을 들여 구글링을 했지만, 역시 천하제일검의 경지는 어렵다는 것을 깨달은 채, 이 에러를 전혀 해결하지 못하고 있었다.
  
...  
  
그래서 이곳 저곳 로그를 찍어보던 중에 `doFilterInternal` 메서드에서 매개변수로 입력받는 HttpServletRequest request에 로그를 찍어봤더니
  
`org.springframework.security.web.header.***HeaderWriterFilter***$HeaderWriterRequest@454fca30`
  
로 나왔다. 그런데 `***HeaderWriterFilter***` 라고 찍혀 있었다. 왜 **`HttpServletRequest`** 객체가 아닌거지?
  
### (Story 1에서 이 아래부터는 구글링 & chatGPT의 대답 70% + 내 추정 30%가 섞인 것임을 미리 알림)

- 검색을 좀 해 봤더니 그 이유는 **`HttpServletRequest`** 객체가 아닌, Spring Security의 내부 구현체인 **`HeaderWriterFilter`**에서 생성한 객체이기 때문인 것으로 파악했다.
- **`HeaderWriterFilter`**는 Spring Security의 필터 중 하나로, HTTP 응답 헤더를 조작하기 위해 사용된다는 것. 구체적으로는 이 필터가 request의 헤더를 수정하거나 보안 헤더를 추가하는 역할을 한다. 그리고 **`HeaderWriterFilter`** 내부에서 **`HeaderWriterRequest`** 객체를 사용하여 HTTP 요청을 래핑한다고 한다.
  
음~ 그렇군~ 문제해결에 도움이 안 되겠군~ 하고 생각하다가 조금 더 검색을 해보니
  
- **`HeaderWriterFilter`**는 모든 HTTP 요청을 처리할 때마다 작동하기 때문에 ***JWT 인증과 무관하게*** 모든 HTTP 요청 및 응답에 대해 작동한다
- 그러니 JWT와는 상관 없는 회원 가입은 물론 회원정보 수정, 회원 조회 등의 HTTP 요청에도 작동된다는 것이다.
  
어, 그렇다면 “모든 HTTP 요청에 대해 토큰을 검증하는 필터링을 할 필요는 없겠네. 일부 HTTP 요청은 이 필터를 생략해도 되겠네.”라는 생각이 기적과 같이 내 머리를 스쳤다. 세상이 날 버리지는 않았다.
  
토큰 검증하는 필터링이 필요없는 요청은 엔드포인트가 /swagger-ui/**, /h2-console/** 을 포함할 것이고 /api/clients/sign-up (회원가입) 및 /api/clients/sign-in (로그인)도 포함할 것이다. 그러나 이 엔드포인트들이 필터링을 스킵할 방법을 구현하는 방법을 몰라서 다시 구글링에 돌입.
  
다행히도 짧은 시간에 위 코드의 주석 (1), (2)번에 해당하는 코드를 추가하여, 토큰 검증하는 필터링이 필요없는 요청은 → JWT 관련 로직을 거치지 않고 다음 필터로 이동되었다. 따라서 회원 가입, 회원정보 수정, 회원 조회에 대한 postman 테스트도 모두 성공!
  
```java
//...

    @Override
    protected void doFilterInternal(HttpServletRequest request, HttpServletResponse response, FilterChain filterChain) throws ServletException, IOException {

        // (1) 토큰이 필요하지 않은 API URI의 배열 구성
        List<String> uriListWithoutToken = Arrays.asList(
            "/swagger-ui/**", "/h2-console/**", "/api/clients/sign-up", "/api/clients/sign-in"
        );

        // (2) 토큰이 필요하지 않은 URI들은 JWT 관련 로직을 거치지 않고 다음 필터로 이동
        if (uriListWithoutToken.contains(request.getRequestURI())) {
            filterChain.doFilter(request, response);
            return;
        }

//...
```
  
(검색결과를 바탕으로 내 추정을 조금 섞어서 원인을 생각해보았기 때문에, 회원과 관련된 기능의 postman 테스트가 실패했었던 원인은 다른 것일 수도 있음. 추후 추적 공부할 예정이다.)
  
그런데 여기가 끝이 아니었다. 이제 2부가 시작된다.
  
---
  
### Story 2
  
doFilterInternal 메서드에 <u>토큰이 필요하지 않은 API URI를 계속 추가</u>하는 것은…. 너무 번거로운 일이다. 하지만 드라마 ‘사랑과 전쟁’이 말도 안 되는 것 같아도 전부 실화 바탕인 것처럼, 어떤 서비스에서 토큰이 필요하지 않은 - 인증정보가 필요하지 않은 API가 <u>**_1천개_**</u>가 있다면 1천개의 URL을 일일이 입력하고 싶겠는가? 상상하기도 싫은 일이다.
  
즉, 위 Story 1에서 말한 방법은 근본적 해결책은 아니다. 그래서 쉽게 할 방법을 찾아보다가… 방법을 찾았다.
  
방법을 찾았다기 보다… 내 실수로 내가 나 스스로를 고생시킨 것이었다. 즉, <u>**_SecurityConfig 클래스에서 필터의 위치를 잘못 설정_**</u> 했기 때문이었다.
  
  
<원래 SecurityConfig에서 SecurityFilterChain filterChain 메서드는 아래와 같았다.>
  
```java
//...

@Bean
public SecurityFilterChain filterChain(HttpSecurity http) throws Exception {

    http
            .csrf().disable()
            .cors().disable()
            .headers(headers -> headers.frameOptions().sameOrigin())
            .sessionManagement().sessionCreationPolicy(SessionCreationPolicy.STATELESS)
	    .and()
	    .addFilterBefore(jwtTokenAuthenticationFilter(), UsernamePasswordAuthenticationFilter.class);

    http
            .authorizeHttpRequests(auth -> auth
                    .requestMatchers(
                            new AntPathRequestMatcher("/"),
                            new AntPathRequestMatcher("/h2-console/**"),
                            new AntPathRequestMatcher("/swagger/ui/**"),
                            new AntPathRequestMatcher("/api/clients/sign-up"),
                            new AntPathRequestMatcher("/api/clients/sign-in")
                    ).permitAll()
                    // 권한 설정이 필요한 페이지 확인 후 변경할 것
                    .anyRequest().permitAll()
            );

    return http.build();
}
// ...
```
  
<u>_**addFilterBefore**_</u>의 위치가 문제였던 것이다! 
  
**`authorizeHttpRequests`** 메서드에는 어떤 엔드포인트가 인증 및 권한 부여를 필요로 하는지를 설정하는데, 위 코드에서와 같이 **`authorizeHttpRequests`**앞에 **`addFilterBefore`** 메서드로 특정 필터를 추가하면, 이 필터는 모든 요청에 대해 실행된다.
  
addFilterBefore가 설치한 필터의 역할은 클라이언트가 JWT 토큰을 사용하여 인증하려고 할 때 먼저 JWT 토큰 기반의 사용자 인증을 수행하는 것이다. 구체적으로는
  
- **`jwtTokenAuthenticationFilter()`**: **`jwtTokenAuthenticationFilter()`** 메서드를 호출하여 사용자 정의 JWT 토큰 기반 인증 필터를 생성한다. 이 필터는 JWT 토큰을 사용하여 사용자 인증 및 권한 부여를 처리한다. 예를 들어, 클라이언트가 JWT 토큰을 제출하면 이 필터는 토큰을 확인하고 해당 토큰에 포함된 사용자 정보를 추출하여 사용자를 인증한다.
- **`UsernamePasswordAuthenticationFilter.class`**: 이 부분은 새로 추가할 필터를 어느 기존 필터 앞에 추가할지 지정한다. 즉, 위의 **`jwtTokenAuthenticationFilter()`**는 Spring Security의 기본 로그인(form-based authentication)을 처리하는 필터 중 하나인 **`UsernamePasswordAuthenticationFilter`** 앞에서 실행되도록 하는 것이다.
  
그런데 **`authorizeHttpRequests`** 메서드에서 권한이 필요 없는 엔드포인트들을 설정했다면 이러한 엔드포인트로의 접근 또는 해당 엔드포인트에서의 정해진 역할 수행에 대한 제한이 없어야 한다. 그런데 **`addFilterBefore`**가 먼저 온다면 인증과 관련 없는 엔드포인트에도 필터가 적용될 수 있어, 이로 인해 (해당 엔드포인트로의 접근 자체는 문제가 없을지 몰라도) 해당 엔드포인트에서의 정해진 역할 수행에는 예상치 못한 동작 또는 에러가 발생할 수 있다.
  
해결책은 간단하다. **`addFilterBefore` 의 위치를 `authorizeHttpRequests`** 메서드 뒤로 옮기**면 된다.**
  
```java
@Bean
public SecurityFilterChain filterChain(HttpSecurity http) throws Exception {

    http
            .csrf().disable()
            .cors().disable()
            .headers(headers -> headers.frameOptions().sameOrigin())
            .sessionManagement().sessionCreationPolicy(SessionCreationPolicy.STATELESS);

    http
            .authorizeHttpRequests(auth -> auth
                    .requestMatchers(
                            new AntPathRequestMatcher("/"),
                            new AntPathRequestMatcher("/h2-console/**"),
                            new AntPathRequestMatcher("/swagger/ui/**"),
                            new AntPathRequestMatcher("/api/clients/sign-up"),
                            new AntPathRequestMatcher("/api/clients/sign-in")
                    ).permitAll()
                    // 권한 설정이 필요한 페이지 확인 후 변경할 것
                    .anyRequest().permitAll()
            )
            ***.addFilterBefore(jwtTokenAuthenticationFilter(), UsernamePasswordAuthenticationFilter.class);***

    return http.build();
}
```
  
그리고 나서 JwtTokenAuthenticationFilter에 추가했던 부분을 다시 삭제하면 된다. (아래 코드에서의 (1),(2)번을 삭제하면 되지만 - 어떤 코드를 추가했었는지를 보여주기 위해 여기에느는 그냥 주석처리만 해둠)
  
```java
//...

    @Override
    protected void doFilterInternal(HttpServletRequest request, HttpServletResponse response, FilterChain filterChain) throws ServletException, IOException {

        // (1) 토큰이 필요하지 않은 API URI의 배열 구성
        //List<String> uriListWithoutToken = Arrays.asList(
        //    "/swagger-ui/**", "/h2-console/**", "/api/clients/sign-up", "/api/clients/sign-in"
        //);

        // (2) 토큰이 필요하지 않은 URI들은 JWT 관련 로직을 거치지 않고 다음 필터로 이동
        //if (uriListWithoutToken.contains(request.getRequestURI())) {
        //    filterChain.doFilter(request, response);
        //    return;
        //}

//...
```
  
큰 깨달음이었다.