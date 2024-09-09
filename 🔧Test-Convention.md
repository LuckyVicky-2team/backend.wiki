## 테스트 커버리지
- `jacoco` 테스트 라인 커버리지 70% 이상

## 테스트 코드 범위

- 단위테스트 (Mockito, Fake 등)
    - Domain
    - Util
- 통합테스트 (SpringBootApp)
    - Controller → RestDocs
    - Service 
    - Facade
- E2E (고려)

## 테스트 메서드 네이밍
<img width="554" alt="image" src="https://github.com/user-attachments/assets/850dca83-8c4e-4a14-a815-4540a9041f7e">

- `@DisplayName` 테스트명 작성
- 테스트 메서드 이름은 한글로 작성하고, 스페이스는 언더바(_)로 변경해서 작성

## 기타
- 삭제,삽입는 `@Transactional`을 사용하여 삭제
- 테스트 전용 application-test.yml 설정 파일 사용

## ArchUnit 을 통한 코드 컨벤션
- 패키지명-클래스명, 어노테이션 검증
- 계층 간 의존성 테스트, 순환참조 검증
