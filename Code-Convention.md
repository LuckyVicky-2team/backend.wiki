# Code Formatting
- **`spotless` 코드 포맷팅을 자동화**
    
    ```
    //build.gradle
    spotless {
        java {
            googleJavaFormat()
            removeUnusedImports()
            trimTrailingWhitespace()
            endWithNewline()
        }
    }
    ```
    
    - 네이버 코드포맷팅 (구글과 네이버 중 하나 선택)
    - googleJavaFormat(): Google의 Java 스타일 가이드에 따라 코드를 포맷팅
    - removeUnusedImports(): 사용되지 않는 import 문을 자동 제거
    - trimTrailingWhitespace(): 각 줄 끝에 있는 불필요한 공백 제거
    - endWithNewline(): 파일 끝에 새 줄 추가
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
- Request => ***Request ( 도메인 + CRUD + Request)
- Response => ***Response ( 도메인 + 기능(알아서 잘..) + Response)
- Dto => ***Response
### Repository
- JpaRepository => 도메인 + Repository
- QueryDSL => 도메인 + Dsl + Repository + Impl
- QureyDSL Interface => 도메인 + Dsl + Repository