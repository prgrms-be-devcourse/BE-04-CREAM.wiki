## Git-Flow Branch
✅main: 실제 운영 환경에 나가있는 코드만 가지고 있는 브랜치이다.

✅dev: main을 기반으로 생성한 브랜치,다음 배포에 나갈 기능(feature)들이 존재한다.

✅feature: 기능을 구현할 때 생성하는 브랜치, 기능을 구현하면 dev에 머지한다.

✅release: dev를 기반으로 생성한 브랜치, 모든 작업이 완료되면 main에 머지한다.

✅hotfix: 장애 상황이 발생하면 main에서 바로 생성하는 브랜치, 오류를 수정하고 main에 머지한다.


## Example of Git-Flow
```java

1. main 브랜치에서 dev 브랜치를 생성한다.

2. dev 브랜치에서 feature/login, feature/logout 브랜치를 생성하고 기능을 구현한다.

3. dev 브랜치로 체크아웃 한 후 feature/login, feature/logout 를 dev 브랜치에 머지한다.

4. dev 브랜치에서 release/1.0 브랜치를 생성한다.

5. main 브랜치로 체크아웃 한 후, release/1.0를 main 에 머지하고 main 을 배포한다.
    만약 새로운 기능을 추가하고 싶다면 dev 브랜치가 아닌 release/1.0 브랜치에서 feature/admin 브랜치를 생성하고 작업한다. 
    작업이 끝나면 release/1.0로 다시 체크아웃 한 후 feature/admin 을 release/1.0 에 머지한다.

6. main 브랜치를 배포한 후 main 브랜치를 dev 브랜치에 머지하여 main과 dev의 싱크를 맞춘다.
```