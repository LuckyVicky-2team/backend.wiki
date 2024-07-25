- **`jacoco` 테스트 커버리지** 70% (고려)
- **`archunit`**
    - 패키지명-클래스명 코드컨벤션
    - 계층 간 의존성 테스트, 순환참조 검증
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
- **`testcontainers`** 통합테스트 (필요하면 )