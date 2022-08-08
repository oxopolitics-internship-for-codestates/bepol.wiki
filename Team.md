# Worklog

# Team Rule
## 팀 규칙

1. CORE TIME
    1. 09:00 ~ 13:00
    2. 09:00 ~ 10:00 : PR관련 코드 리뷰 & Merge
    3. 10:00 ~ 13:00 : 모각코 & 이슈 공유
2. COMMUNICATION
    1. 시간 상관 없이 **크고 작은 이슈** 모두 디스코드에 공유하기
    2. 에러 상황이 1시간 이상 지속되면 바로 팀원들에게 공유하기
3. 의견 충돌시
    1. 2대 2 상황에 **사다리타기**로 결정
    2. 과반수 상황일 때는 과반수 의견에 따르기
4. 😭 CORE TIME 지각시
    1. 인당 주 1회, 최대 10분까지는 허용
    2. a 이상으로 지각시, 팀원들에게 작은 기프티콘 쏘기 (ex. 편의점 사탕 기프티콘)
5. 업무 분배
    1. 속도 차이 발생시
        1. 개인 업무가 끝나면 다른 팀원 서포트해주기. 
            1. 완성한 태스크 카드 개수의 차이가 2~3개 이상 날 때
6. Dev-log & Error-handling log 권유

## 커밋 메시지 규칙

제목만 작성하기

```
##### 예시

# 새 코드 추가
Feat: 게시판 생성 기능 추가

# 코드 수정
	## 성능 향상 목적 - 이미 있는 기능에 성능 추가
	Upgrade: 게시판 해시태그 성능 추가

	## 리팩토링
	Refactor: controller 리팩토링

	## 사소한 수정
	Chore: controllers.user.controller.js user_id를 userId로 변경

	## 오류 수정
	Fix: controllers/user.controller.js 오류 수정

# 코드 삭제
	Delete: controllers/user.controller.js 코드 삭제

# 코드 이동
	Move: controllers/user.controller.js의 유저 생성 관련 코드 controllers/user2.controller.js에 이동
```

## Lint 규칙

☑️ var 사용 금지

☑️ double quote만 사용하기 

☑️ 들여쓰기 → 탭 금지, 스페이스바 두번으로!!

☑️ 키워드 다음에 스페이스 한번!!

☑️ 프리티어 설치하고 규칙에 따르기 - 설정 통일하기

## 주석 처리

본인 담당 코드 위에 작성자 주석 작성하기

```jsx
/**
	* @코드작성자:  이승연
	* @기능: 유저 생성 기능 API 구현
	* @부가설명: ~~~~~
	* @POST /users/signup
	*/
```

## 브랜치 이름 형식

main

dev

feature - feature/기능명_작성자명 (ex. feature/login_seungyeon)

## PR 형식

- PR 제목
    
    ```
    [Server] 유저 로그인 기능 구현
    ```
    
- PR 본문
    
    ```
    ### PR 타입
    -[ ] 기능 추가
    -[ ] 기능 수정
    -[ ] 기능 삭제
    -[ ] 의존성, 환경 변수, 빌드 관련 코드 업데이트
    
    ### 반영 브랜치
    feature/login_seungyeon -> dev
    
    ### 변경사항
    ✔︎ 로그인 시 소셜 로그인 구현 추가 (controllers/user.controller.js)
    
    ### 특이사항 (선택)
    ~~~~~
    ```
    

## Issue 형식 (Task card)

제목

```
[📌 Task Card] 유저 로그인 구현하기 
```

본문

```
### **ISSUE**

- Group: `B Team`
- Type: `Setting` | `Feature` | `Refacotring` 
- Detail: 유저 로그인 구현하기

### **TODO**

- [x] 라우팅 설정하기
- [x] 유저 로그인 controller 구현하기
- [x] 유저 로그인 DML 구현하기 (INSERT)

### **Estimated time**

### **`1.5h`**

### **Labels**

- Estimated time: `E: 1.5h`
- Group : `A Team`
- Urgency: `High`
```

label - `feature`, `setting`, `refactoring`, `1h`, `2h`, `3h`, `4h`, `High`, `Middle`, `Low`, `bare minimum`, `advanced`, `client`, `server`

## 파일 & 생성자 & 변수 이름 형식

- 변수명: camel-case (ex. userId)
- 파일명 & 생성자명: pascal-case (ex. UserLogin)

## 버전 통일

node: v.16.13.0

npm: v.8.1.0
# Team Stack
### Client
![image](https://img.shields.io/badge/FRONT-JavaScript-%23F7DF1E?style=for-the-badge&logo=JavaScript)

![image](https://img.shields.io/badge/FRONT-HTML-%23E34F26?style=for-the-badge&logo=HTML5)

![imgae](https://img.shields.io/badge/FRONT-Styled%20Components-%23DB7093?style=for-the-badge&logo=styled-components)

![image](https://img.shields.io/badge/FRONT-React-%2361DAFB?style=for-the-badge&logo=React)

![image](https://img.shields.io/badge/FRONT-Redux-%23764ABC?style=for-the-badge&logo=Redux)



### Server
![image](https://img.shields.io/badge/BACK-JavaScript-%23F7DF1E?style=for-the-badge&logo=JavaScript)

![image](https://img.shields.io/badge/BACK-Node.js-%23339933?style=for-the-badge&logo=Node.js)

![image](https://img.shields.io/badge/BACK-EXPRESS-%23000000?style=for-the-badge&logo=Express)

![image](https://img.shields.io/badge/BACK-MongoDB-%2347A248?style=for-the-badge&logo=MongoDB)

![image](https://img.shields.io/badge/BACK-Mongoose-%2347A248?style=for-the-badge&logo=MongoDB)

![image](https://img.shields.io/badge/BACK-AWS%20ec2-%23232F3E?style=for-the-badge&logo=Amazon%20AWS)

![image](https://img.shields.io/badge/BACK-AWS%20RDS-%23527FFF?style=for-the-badge&logo=AMAZON%20RDS)