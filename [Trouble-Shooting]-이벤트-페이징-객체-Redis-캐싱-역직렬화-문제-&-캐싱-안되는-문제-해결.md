## 🔆**문제 발생**

Redis를 사용하여 포인트 내역 조회를 캐싱하는 과정에서 다음과 같은 문제가 발생:

1. **`LocalDateTime` 직렬화 문제**:
    - Jackson이 기본적으로 Java 8 `LocalDateTime` 타입을 배열 형식으로 직렬화
    - 이로 인해 Redis에서 데이터를 직렬화/역직렬화할 때 오류 발생
2. **역직렬화 오류**:
    - Redis 캐시에서 데이터를 조회할 때, Jackson이 `LinkedHashMap`으로 데이터를 반환하며 특정 DTO 클래스로 캐스팅 실패
3. **Spring Data의 `Pageable` 객체는 Redis에서 직렬화/역직렬화가 불가능 문제**
    - **DTO로 변환 후 저장**
        - `Pageable`을 직접 저장하는 것이 아니라, **`page`, `size`, `sort` 정보를 DTO로 변환**해서 Redis에 저장하는 방식
4. **`condition = "#request == null"` 속성 설정 →  내부 필드 값이 다 null이어도 null이 아닌 것으로 평가되는 문제 발생**
    - `@Cacheable`의 `condition = "#request == null"` 조건은 객체 자체가 **`null`인지** 확인합니다.
    
    <aside>
    

💡 `EventSearchRequest` 객체가 메모리에 생성되어 있지만 내부 필드 값이 모두 `null`이어도 조건은 `false`로 평가되는 것을 확인
    </aside>

## 🔆**해결 과정**

### 1. `LocalDateTime` 배열 형식 직렬화 문제 해결

- **목적**: Jackson이 `LocalDateTime` 타입을 배열이 아닌 ISO-8601 형식으로 직렬화
- **시도한 방법**:
    
    ```java
    objectMapper.registerModule(new JavaTimeModule());
    objectMapper.disable(SerializationFeature.WRITE_DATES_AS_TIMESTAMPS);
    ```
    
- **결과**: 직렬화 문제는 해결되었으나 역직렬화 시 `LinkedHashMap` 캐스팅 문제가 발생

---

### 2. DefaultTyping 설정 추가

- **목적**: Redis 에서 객체 타입 정보를 포함해 정확히 역직렬화
- **시도한 방법**:
    
    ```java
    GenericJackson2JsonRedisSerializer serializer =
        new GenericJackson2JsonRedisSerializer(ObjectMapper.DefaultTyping.NON_FINAL);
    ```
    
- **결과**:
    - 날짜 형식은 제대로 출력되었으나, 응답 데이터에 `@class` 속성이 포함됨
    - 재요청 시 Jackson 이 `@class` 정보를 처리하지 못하며 역직렬화 오류 발생

---

### 3. `GenericJackson2JsonRedisSerializer` 대체

- **목적**: `@class` 속성 문제와 직렬화/역직렬화 문제를 동시에 해결
- **시도한 방법**:
    - `Jackson2JsonRedisSerializer`를 사용하여 응답 DTO 타입을 커스텀 Page객체로 명시적으로 지정:
        
        ```java
        .serializeValuesWith(
        RedisSerializationContext.SerializationPair.fromSerializer(
        new Jackson2JsonRedisSerializer<>(objectMapper, PageResponse.class)));
        ```
        
- **결과**:
    - 직렬화 및 역직렬화 문제가 모두 해결

### 4. condition = "#request == null" 속성문제 해결
  - 검색할때는 캐싱 X 
  - 초반에 웹을 틀었을때 페이징 처리를 한 이벤트들이 최대 조회 → 페이징 처리만 캐싱
  - 내부 필드들이 모두 `null`인지 검사하려면 `condition`에서 `#request` 내부 필드를 개별적으로 확인 or 유틸리티 메서드를 생성

 - **condition 속성에서 사용된 DTO 안의 isAllFieldsNull 메서드(유틸리티 메서드 생성)**

      ```java public boolean isAllFieldsNull() {
        return nameKeyword == null &&
                descriptionKeyword == null &&
                startDate == null &&
                endDate == null &&
                isDelete == null &&
                eventStatus == null;
       }         
    ```

 - **Service에서 @Cacheable + condition 속성 사용**

    ```java @Transactional(readOnly = true)
    @Cacheable(value = "eventPageCache",
            key = "T(String).format('%s:%s', #pageable.pageNumber, #pageable.pageSize)",
            condition = "#request != null && #request.isAllFieldsNull()")
    @Override
    public PageResponse<EventSearchResponse> searchEvent(Role userRole, EventSearchRequest request, Pageable pageable) {

        if(userRole == Role.USER){
            validateIfUserNonNullFields(request.getStartDate(), request.getEndDate(), request.getEventStatus());
        }

        return eventMapper.toPageResponse(couponEventRepository.searchEventByRole(userRole, request, pageable));
    }
     ```
- **결과**:
    - Redis에 request안의 내부 필드들이 모두 null일때만 저장되는 것 확인

- ### 🔆Custom Page 객체 - PageResponse Record
    
    ```java
    @Schema(description = "Page Custom RESPONSE")
    @Builder
    public record PageResponse<T extends Serializable>(
            int totalPages,
            int pageNumber,
            List<T> content
    ) implements Serializable {
    
        @Serial
        private static final long serialVersionUID = 673832261630062356L;
    }
    ```
    
- ### 🔆Mapper + Mapstruct에서 Custom Page 객체 사용
    
    ```java
    @Mapper(componentModel = "spring")
    public interface EventMapper {
    
    		 ...
    
        default <T extends Serializable> PageResponse<T> toPageResponse(Page<T> page) {
            return new PageResponse<>(
                    page.getTotalPages(),
                    page.getNumber() + 1,
                    page.getContent()
            );
        }
    }
    ```

### 🔆**`@Serial` 어노테이션**

- `@Serial`은 직렬화와 관련된 **특정 필드** 및 **메서드**에만 사용하도록 설계된 어노테이션!! -> Java 14에서 도입된 기능
- **가독성 향상**: 코드 리뷰나 유지보수 시, 이 필드나 메서드가 직렬화에 사용된다는 것을 명시적으로 알릴 수 있다.
- **검증 기능**: 컴파일러가 어노테이션의 사용이 적절한지 검사하여, 잘못된 사용을 방지.

## 🔆해결

- 599ms -> 9ms 약 65배 조회 성능 증가

<image src="https://github.com/user-attachments/assets/9204adb6-6359-466f-8ce2-77a863a6d574" width="1100" height="900"></image>
