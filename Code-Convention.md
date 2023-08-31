> Code Convention의 기본 base는 다음 링크를 참고하여 지정했습니다.   
> [링크 바로가기](https://naver.github.io/hackday-conventions-java/)

# 1. 이름
#### 1-1. @Entity 클래스   
- `@Table` 의 name 속성은 대문자와 언더스코어(_)를 사용하여 복수형으로 작성합니다.
- `@Column` 의 name 속성은 대문자와 언더스코어(_)를 사용하여 작성합니다.
- `@Id` 가 붙은 `@Column` 의 name 속성은 "ID"로 작성합니다.




#### 1-2. 패키지 이름은 소문자로 구성
패키지 이름은 소문자를 사용하여 작성한다. 단어별 구문을 위해 언더스코어(_)나 대문자를 섞지 않는다.

나쁜 예
```java
package com.navercorp.apiGateway
package com.navercorp.api_gateway
```

좋은 예
```java
package com.navercorp.apigateway
```