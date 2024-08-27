## validation 관련 PR
- [Validated 관련 리뷰](https://github.com/LuckyVicky-2team/backend/pull/186)


## MethodArgumentNotValidException (@Valid)
- @ModelAttribute(Multipart/form-data) - Class DTO
- @ModelAttribute(QueryString) - Class DTO
- @RequestBody

## ConstraintViolationException (@Validated)
- @PathVariable
- @RequestParam(QueryString) -> @Validate(클래스) -> Validation(@NotNull 제외)
- @PathVariable -> @Validated(클래스) -> Validation(@NotNull 제외)

## MissingServletRequestParameterException
- @RequestParam & @NotNull : 무조건 @RequestParam에 있는 Null Check가 먼저 실행되어 이 섹션에 있는 Exception이 발생

## HandlerMethodValidationException
- @RequestParam(QueryString) -> @Validated(파라미터) -> Validation(@NotNull 제외)
- @PathVariable -> @Validated(파라미터) -> Validation(@NotNull 제외)

## NoResourceFoundException
- @PathVariable 자체가 Null인 경우


## 참고하면 좋은 글
- [Spring Boot Bean Validation 제대로 알고 쓰자](https://kapentaz.github.io/spring/Spring-Boo-Bean-Validation-%EC%A0%9C%EB%8C%80%EB%A1%9C-%EC%95%8C%EA%B3%A0-%EC%93%B0%EC%9E%90/#)
- [데이터 매핑 - @ModelAttribute, @RequestParam, @RequestBody, @RequestPart](https://velog.io/@bushyerin/RequestParam-RequestBody-RequestPart)