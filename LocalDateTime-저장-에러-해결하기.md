# Resolving 'LocalDateTime' Storage Error
### Written By [Jisoo Oh](https://github.com/5jisoo)

## 문제 상황
LocalDateTime을 DynamoDB에 저장하려고 했으나, 다음과 같은 에러가 발생함.
```
InvalidDefinitionException: Joda date/time type `org.joda.time.LocalDateTime` not supported by default
```
- DateTime도 동일한 오류 발생

## 해결 과정
LocalDateTime parsing 에러로 추측 → 직접 LocalDateTime을 바꿔주는 Custom Converter를 작성함.
```java
    public static class LocalDateTimeConverter implements DynamoDBTypeConverter<Date, LocalDateTime> {
        @Override
        public Date convert(LocalDateTime source) {
            return Date.from(source.toInstant(ZoneOffset.UTC));
        }

        @Override
        public LocalDateTime unconvert(Date source) {
            return source.toInstant().atZone(TimeZone.getDefault().toZoneId()).toLocalDateTime();
        }
    }
```

이후, 사용하고자 하는 Entity의 attribute위에 추가해줌!
- BaseEntity의 LocalDateTime attribute에@DynamoDBTypeConverted(converter = LocalDateTimeConverter.class) 애노테이션 추가해줌.
```java
public class BaseEntity {
    
    ...

    @LastModifiedDate
    @DynamoDBAttribute
    @DynamoDBTypeConverted(converter = LocalDateTimeConverter.class)
    private LocalDateTime lastModifiedDate;

    ...
}
```


## 참고 자료
- [Spring Boot에서 Repository로 DynamoDB 조작하기 (1) - 우아한 기술 블로그](https://techblog.woowahan.com/2633/)