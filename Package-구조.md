## 🕸️Package
`(file)` 은 패키지명과 네이밍을 통일하는 의미 입니다.

```
src/main/java
└── v1
    ├── common
    │   ├── utils
    │   │   └── stringUtil
    │   ├── converter
    │   ├── constants
    │   └── exception
    │       └── advice
    │           └── Exception
    ├── config
    ├── security
    │   └── jwt
    └── domain
        ├── user
        │   ├── entity
        │   │   └── enums
        │   ├── repository
        │   │   └── projection(file)
        │   │   └── Repository(file)
        │   ├── controller
        │   │   └── request
        │   │   └── Controller(file)
        │   ├── service
        │   │   └── response
        │   │   └── Service(file)
        │   └── config
        └── boardgame
            └── ...

test/java/boardgo
└── v1
    ├── integration (통합 테스트)
    │   └── user
    │       ├── controller
    │       ├── service
    │       └── repository
    └── unit (단위 테스트)
        └── user
            ├── controller
            ├── service
            └── fake

```