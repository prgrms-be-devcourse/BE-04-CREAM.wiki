# Fields Setting

### 1️⃣ Status

- Backlog: 프로젝트 기간동안 해야할 작업
- Ready: 현재 진행중인 스프린트에 해당하는 작업
- In progress: 현재 개발중인 작업
- In review: 현재 코드 리뷰가 진행중인 작업
- Done: 개발이 종료된 작업

### 2️⃣ Sprint

- Sprint1: `08/31` ~ `09/06`
- Sprint2: `09/07` ~ `09/13`
- Sprint3: `09/14` ~ `09/20`

### 3️⃣ Date

- 업무를 시작한 날짜를 선택합니다.

### 4️⃣ Labels

- 아무것도 선택하지 않습니다.

### 5️⃣ Types

- enhancement: 개발 코드
- documents:
    - .gitignore
    - build.gradle
    - *.yaml
    - *.xml
    - Rest-Docs

# Workflows Setting

### 1️⃣ ****Issue closed****

issue 를 Closed 할 경우

해당 issue의 status 가 Done 으로 변경됩니다.

### 2️⃣ ****Pull request merged****

pull request 가 merge 될 경우 

해당 issue의 status 가 Done 으로 변경됩니다.

### 3️⃣ ****Code review requested****

pull request 에 review 가 설정되어 있다면

해당 issue의 status 가 In review 로 변경됩니다.

**REF**

- https://docs.github.com/en/issues/planning-and-tracking-with-projects/understanding-fields/about-iteration-fields