# 📝Commit 메세지

- **commit 시 단일 책임 원칙(SRP)** 지키기
- 기능 단위로 commit
    - Service 계층의 회원생성 기능 개발 시 commit
    - Service 계층의 회원삭제 기능 개발 시 commit

```java
type: class 명, 파일 명, 기술명, 라이브러리명 등 상세하게 기술

body: 리스트 형식으로 작업 내용 상세 기술 (option)
```

## Feat

- 신규 기능 개발
- 테스트 코드 포함

## Refactor

- 기존 개발된 코드를 리팩토링

## Fix

- 기존 개발된 코드를 수정

## Chore

- 오탈자 수정
- 주석, 공백 추가
- docs 문서화
- 패키지 변경, 수정, 이동 등