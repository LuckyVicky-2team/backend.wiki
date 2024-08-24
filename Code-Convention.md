# Code Formatting
- **`spotless` 코드 포맷팅을 자동화**
   - **gradle pre-commit 생성**
    - commit 전 spotless 자동 실행 후 commit
   - **깃헙 액션 코드 검증 자동화** (CI)
- **`testcontainers`** 통합테스트 (도커가 필요한 인프라라면 활용)

# 변수명
## 클래스
### Controller
- ***ControllerV1 
- 하나의 기능과 일치하게 만들기

### Service
- ***ServiceV1 (구체클래스)
- ***UseCaseV1 (인터페이스)

### Dto
- Request => ***Request
   - 도메인 + CRUD + Request
- Response => ***Response
   - 도메인 + 기능 + Response
- Projection => ***Projection

### Repository
- JpaRepository => 도메인 + Repository
- QueryDSL => 도메인 + Dsl + Repository + Impl
- QureyDSL Interface => 도메인 + Dsl + Repository