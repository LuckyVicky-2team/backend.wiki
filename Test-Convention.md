## 테스트 코드 범위

- 단위테스트 → SpringBootApp X , Mocking
    - Controller ❌
    - Service 🔺
    - Domain ✅
- 통합테스트 → SpringBootApp O
    - Controller → RestDocs ✅
    - Service / DB(o)  ✅
- E2E 🤼 (고려)