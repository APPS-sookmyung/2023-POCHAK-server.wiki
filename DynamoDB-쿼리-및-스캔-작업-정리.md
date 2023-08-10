# DynamoDBMapper Query and Scan Operations
### Written by [Jisoo Oh](https://github.com/5jisoo)

## Query 작업
### 구현 목표
KeyConditionExpression 작동 확인하기
- PK가 동일하고 SK가 USER#로 시작하는 데이터를 전부 가져오기

### 코드
```java
```

## Query with Filter
### 구현 목표
KeyCondition으로 나온 결과에 필터 표현식 작성하기
- status가 `PUBLIC`인 데이터만 가져오기

### 코드
```java
```

## Sorting
### 구현 목표
최신 순 정렬하기
- SK(allowedDate)를 기준으로 게시글을 최신 순 정렬한 값을 가져오기 (기본은 오래된 순으로 정렬됨.)

### 코드
```java
```

## 참고 자료
- [DynamoDBMapper 쿼리 및 스캔 작업](https://docs.aws.amazon.com/ko_kr/amazondynamodb/latest/developerguide/DynamoDBMapper.QueryScanExample.html)
- [DynamoDB의 쿼리 작업](https://docs.aws.amazon.com/ko_kr/amazondynamodb/latest/developerguide/Query.html)