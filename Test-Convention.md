## 테스트 커버리지
- **`jacoco` 테스트 커버리지** 70% (고려, 낮추거나 높일 수도 있음)

## 테스트 코드 범위

- 단위테스트 → SpringBootApp X , Mocking (Mockito, Fake 등)
    - Controller ❌
    - Service 🔺
    - Domain ✅
- 통합테스트 → SpringBootApp O
    - Controller → RestDocs ✅
    - Service / DB(o)  ✅
- E2E 🤼 (고려)

## 테스트 메서드 네이밍
<img width="554" alt="image" src="https://github.com/user-attachments/assets/850dca83-8c4e-4a14-a815-4540a9041f7e">

- DisplayName을 작성하고, 테스트 메서드 이름은 DisplayName의 공백을 언더바(_)로 변경해서 작성한다.

## 테스트 시 데이터 삽입, 삭제
- 삭제는 `@Transactional`을 사용하여 삭제.
- 삽입은.. 논의 !

## 테스트 최적화

## 테스트 Application yaml

## ArchUnit
- 패키지명-클래스명 코드컨벤션
- 계층 간 의존성 테스트, 순환참조 검증
