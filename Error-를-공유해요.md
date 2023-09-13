# Error 공유 페이지 입니다. 


### **문제 발생 상황**
module-domain에 @SpringBootTest 테스트 코드 작성시 autowired 문제가 발생해요..!

[문제 원인] 

module-domain에서 @SpringBootApplication이 없어서 문제가 발생하는 문제. 

[해결 방법] 

![image](https://github.com/BeomSeogKim/TIL/assets/110332047/0e694e89-6ede-4de6-a1e2-c49809d0f20c)

위 그림과 같이 상위 경로에 다음 코드를 넣어줍니다. 

```java
package com.programmers.dev;

import org.junit.jupiter.api.Test;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.boot.test.context.SpringBootTest;

@SpringBootTest
@SpringBootApplication
public class ModuleApiApplicationTest {

    @Test
    void contextLoads() {

    }
}
```