# Error 공유 페이지 입니다. 

### *module-domain에 @SpringBootTest 테스트 코드 작성시 autowired 문제가 발생해요..!*

<details>
<summary>[해결 방법]</summary>

<!-- summary 아래 한칸 공백 두어야함 -->



module-domain에서 @SpringBootApplication이 없어서 문제가 발생하는 문제. 

![image](https://github.com/BeomSeogKim/TIL/assets/110332047/0e694e89-6ede-4de6-a1e2-c49809d0f20c)

위 그림과 같이 상위 경로에 다음 코드를 넣어줍니다. 

```java
package com.programmers.dev;

import org.junit.jupiter.api.Test;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
public class ModuleApiApplicationTest {
}
```
</details>

### *JWT 토큰을 사용한 권한 인증 테스트에서 인증이 되지 않아요..!*

<details>
<summary>[해결 방법]</summary>

<!-- summary 아래 한칸 공백 두어야함 -->
1. 스프링 시큐리티 설정파일(SecurityConfiguration.class)을 편리하게 사용하기 위해 @WebMvcTest 대신 @SpringBootTest를 사용하여 컨트롤러 테스트 진행

![image](https://github.com/prgrms-be-devcourse/BE-04-CREAM/assets/70372188/04785f00-b36b-42ee-b3d3-028ee8844702)

2. .apply(SecurityMockMvcConfigurers.springSecurity()) 추가

![image](https://github.com/prgrms-be-devcourse/BE-04-CREAM/assets/70372188/ac511991-4c17-4400-a39c-d18029178c4e)

3. JwtTokenUtils, JwtConfigure 클래스를 통해 직접 액세스 토큰 생성
```java
    @Autowired
    private JwtConfigure jwtConfigure;

    ...

    private String getAccessToken(Long userId, UserRole userRole) {
        return "Bearer " + JwtTokenUtils.generateAccessToken(String.valueOf(userId), userRole.toString(), jwtConfigure.getSecretKey(), jwtConfigure.getAccessTokenExpiryTimeMs());
    }
```

4. 생성된 액세스 토큰을 AUTHORIZATION 헤더에 넣는다.
![image](https://github.com/prgrms-be-devcourse/BE-04-CREAM/assets/70372188/688e0bc0-67fb-4f11-83bf-15960f475a8e)

[사용 예시 바로가기](https://github.com/prgrms-be-devcourse/BE-04-CREAM/blob/97e8dcb967fc91e134a674e3d4814422bc1c7060/module-api/src/test/java/com/programmers/dev/inventory/ui/InventoryControllerTest.java)
</details>


### *멀티모듈 사용 시 런타임 시점에서 Lombok 이 적용되지 않아요..!*

<details>
<summary>[해결 방법]</summary>

<!-- summary 아래 한칸 공백 두어야함 -->
```java
annotationProcessor 'org.projectlombok:lombok'
```
Lombok dependencies 를 가진 모듈을 의존하고 있는 모듈일지라도, 해당 모듈에 annotationProcessor 가 적용되지 않았다면 런타임 시점에서 Lombok 관련 어노테이션이 적용되지 않는다.

Lombok 을 사용하는 모든 모듈에서 Lombok annotationProcessor 가 정상적으로 적용됐는지 확인하자.
</details>


### *멀티모듈 사용 시 @Component를 명시해주어도 Spring Bean으로 등록되지 않아요..!*

<details>
<summary>[해결 방법]</summary>

<!-- summary 아래 한칸 공백 두어야함 -->
`@ComponentScan`이 Spring Bean으로 등록하는 방법
- `value` 혹은 `basePackages`의 값으로 component scan의 시작지점을 명시할 수 있다.
- 위의 값들을 명시하지 않으면 `@ComponentScan`이 작성된 패키지 아래의 모든 `@Component`, `@Bean`을 찾아서 Spring Bean으로 등록한다.

**이는 다른 모듈이라도 패키지 구조가 동일하다면 다른 모듈에도 적용됨.**
예시) `module-api`의 `@ComponentScan`의 위치 : src/main/java/com/programmers 일 경우, `module-domain`의 src/main/java/com/programmers 하위에 있는 Spring Bean도 등록한다.

따라서 처음 프로젝트 생성하였을 경우 `src/main/java/com/programmers/dev`에 생성된 `ModuleApiApplication`클래스를 `src/main/java/com/programmers`로 옮겨주었더니 모든 Spring Bean들을 등록해주는것을 확인할 수 있다. 
</details>