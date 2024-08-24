## 🕸️Package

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
        │   │   └── projection
        │   │   └── response
        │   │   └── Repository(file)
        │   ├── controller
        │   │   └── request
        │   │   └── Controller(file)
        │   ├── service
        │   │   └── Service(file) - Entity, response
        │   │   └── response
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