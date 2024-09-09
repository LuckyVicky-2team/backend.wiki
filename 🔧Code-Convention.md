# Code Formatting
- **`spotless` 코드 포맷팅을 자동화**
   - **gradle pre-commit 생성**
    - commit 전 spotless 자동 실행 후 commit
   - **깃헙 액션 코드 검증 자동화** (CI)
- **`testcontainers`** 통합테스트 (도커가 필요한 인프라라면 활용)

# 변수명
## 클래스
### Controller
- ***Controller 
- 같은 도메인 내에서도 하나의 기능 단위로 만들기

### Service
- ***UseCaseV1 (인터페이스)
- ***ServiceV1 (구체클래스)

### Dto
- Request → ***Request
   - controller 의 클라이언트 요청데이터
   - 네이밍: 도메인 + CRUD + Request
- Response → ***Response
   - controller 의 클라이언트 응답데이터
   - 네이밍: 도메인 + 기능 + Response
- Projection → ***Projection
   - repository 의 응답데이터

### Repository
- JpaRepository
   - 네이밍: 도메인 + Repository
   - 예: MeetingRepository
- QureyDsl (인터페이스)
   - 네이밍: 도메인 + Dsl + Repository
   - 예: MeetingDslRepository
- QueryDslImpl (구체클래스)
   - 네이밍: 도메인 + Dsl + Repository + Impl
   - 예: MeetingDslRepositoryImpl
