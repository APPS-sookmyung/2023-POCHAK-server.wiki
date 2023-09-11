# Paginating table query results
### Written by [Jisoo Oh](https://github.com/5jisoo)

## DDB에서 페이징이 필요한 이유
[공식 문서](https://docs.aws.amazon.com/ko_kr/amazondynamodb/latest/developerguide/Query.html)에도 언급되어 있지만, DynamoDB의 단일 쿼리 작업은 최대 `1MB`의 데이터만 가져올 수 있다. 그렇기에 우리 어플리케이션에서 프로필 탭에서 자신이 찍힌 게시글과 찍은 게시글을 조회할 때 다음과 같은 페이징이 필요하다고 판단하여 리팩토링을 진행하게 되었다.
- 물론 성능 측면도 고려해보았을 때, 페이징 적용을 언젠가 해야되리라 생각하고 있었다 ..

## 페이징 쿼리 목표
1. 