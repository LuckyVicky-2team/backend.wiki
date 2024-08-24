## Map Struct
[네이버 클라우드 플랫폼 개발 팀에서 MapStruct 활용하는 법](https://medium.com/naver-cloud-platform/%EA%B8%B0%EC%88%A0-%EC%BB%A8%ED%85%90%EC%B8%A0-%EB%AC%B8%EC%9E%90-%EC%95%8C%EB%A6%BC-%EB%B0%9C%EC%86%A1-%EC%84%9C%EB%B9%84%EC%8A%A4-sens%EC%9D%98-mapstruct-%EC%A0%81%EC%9A%A9%EA%B8%B0-8fd2bc2bc33b)
## Object Mapping 방식
### Request
Request → User (Create).  

### Response
User → Dto(Response)
#### Projection 필요 시
- 비즈니스 로직 : Dto(Projection) → User → Dto(Response)
   - User에 대한 역할 : User 도메인 내에 비즈니스 로직을 사용하기 위함
- 비즈니스 로직 없을 시 : Dto(Projection) -> Dto(Response)