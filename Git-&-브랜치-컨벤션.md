## Git 컨벤션
- PR merge : dev 브랜치 merge 시 squash and merge 사용
    - PR 단위로 커밋 히스토리에서 관리 가능

- PR 제목은 대괄호 안에 키워드, 추적하기 쉽게 작업 내용을 간단히 설명
    - ex) [소셜 로그인] 사용자는 카카오 또는 애플 인증으로 로그인할 수 있다.

## 브랜치 관리
- mono repository (fork 하지 않음)

## 브랜치 컨벤션
```
feat-#22-user-login
```
### prefix
- feat : 새로운 기능 추가

- fix : 버그 수정

- refactor : 성능 개선 등의 리팩토링 수행, 코드 변경 x

- docs : 문서 작업(ex. API 명세)

- chore : 빌드 스크립트 수정 등의 개발외 작업

### infix
- #01, 이슈 번호

### postfix
- content, 작업 내용을 간단히 설명


