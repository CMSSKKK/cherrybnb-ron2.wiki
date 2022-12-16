# 1. 테이블 설계, API 초안

### 📍 했던 의사결정
한 주간 작업할 내용들을 리스트로 정리한 뒤 페어 프로그래밍으로 작업을 수행하도록 합니다. 

### 📍 결정을 한 이유
새로 접해보는 기술이나 지식들이 많아 설계와 같이 중요하고 빠르게 처리할 수 있는 부분들을 페어 프로그래밍을 통해 해결하고 이 후 학습을 통해 추가 요구사항들을 구현하기 위해!

### 📍 결과 & 배운 점

1. 테이블 설계
  ![tables drawio (5)](https://user-images.githubusercontent.com/47964708/170616545-a5f0e3b1-e672-413d-b00a-46eb6f8ee58e.png)  

#### 구현 고려 사항
- 룸 가격의 빈도, 분포도를 전달해주어야 하는데 모든 룸의 가격을 조회해서 호출하지 말고 룸이 insert 될때 `Frequency` table 가격 범위 별 count를 증가시키는 것으로 구상
  - room이 삭제되거나 가격이 수정 될 때를 고려해야함
  - room의 가격을 평일 가격, 주말 가격으로 구분한다면?

2. API 설계

  - API 초안 목록
    - Room
      - GET rooms/{id} 숙소정보 상세 조회
      - GET rooms/{region} 숙소목록 지역정보만으로 조회
      - GET rooms/ 숙소 목록 상세 조건으로 조회 (다음 PR 에 구현)
      - GET rooms/prices 숙소 가격대 분포(빈도값) 조회 (다음 PR 에 구현)
    
    - Reservation
      - POST /reservations 숙소 예약하기
      - DELETE /reservations/{id} 숙소 예약 취소하기
      - GET /reservations/{id} 예약 상세 조회
      - GET /reservations 예약 리스트 조회

    - Wish
      - GET /wishes 위시 리스트 목록 조회
      - POST /wishes 위시 리스트에 추가
      - DELETE /wishes/{id} 위시 리스트에서 제거

3. API 문서화

  - http://13.124.144.165/swagger-ui/index.html#/room-controller
 
# 2. 서버 아키텍처 설계 공동 작업

### 📍 했던 의사결정
호눅스 서버 아키텍처 설계 강의를 참고하여 인터넷 게이트워이, 서브넷, 서브넷 그룹 각자 공부한 뒤 강의 내용을 다시 보지 않고 부딪혀보기로 결정했습니다. 또한 다른 멤버들에게 묻지 않고 직접 해결해보면서 배워보기로 했습니다.

### 📍 결정을 한 이유
따라치기만 하면 그와 연관된 부분들을 상세히 살피지 않고 넘어갈 수 있기 때문에 삽질하는 과정에서 최대한 이해도를 높히기 위해!

### 📍 결과 & 배운 점

1. 깃 액션, 도커 이미지를 사용한 배포

  - ![1_](https://user-images.githubusercontent.com/47964708/170633371-b519afe8-0b4b-4629-8fcd-fb2364d39c5a.png)  


# 3. MySql spatial 데이터 타입, Jpql 에서 제공하는 기능(within) 을 사용

### 📍 했던 의사결정

- 특정 지점을 기준으로 일정 반경 내의 숙소 정보를 읽어오기로 결정

### 📍 결정을 한 이유

- 지도에서 검색한 숙소들의 위치를 출력하기 위해 직접 로직을 작성하기보다 MySql 에서 제공하는 데이터 타입 및 함수를 사용하는 것이 효율적이라 생각!
  - spatial: ST_WITHIN
  - jpql: within

```sql

-- Jpql
select
        a 
    from
        Address a 
    where
        within(a.coordinate, :circle) = true

-- Sql
select
            address0_.address_id as address_10,
            address0_.all_address as all_addr20,
            address0_.city as city30,
            address0_.coordinate as coordina40,
            address0_.state as state50,
            address0_.street as street60,
            address0_.zipcode as zipcode70 
        from
            address address0_ 
        where
            STWithin(address0.coordinate, ?)=1
```

### 📍 결과 & 배운 점
<img width="507" alt="2022-06-03_11 40 22" src="https://user-images.githubusercontent.com/47964708/171776213-185e0e84-3ec1-48fc-961a-c8672f064aba.png">  

공식자료: https://dev.mysql.com/doc/refman/8.0/en/spatial-types.html

# 4. 외부 API 를 사용하여 공간 데이터를 활용 (서울 열린 데이터 광장, 카카오 맵 API)

### 📍 했던 의사결정

- 숙소 정보와 같은 핵심 데이터를 직접 data.sql 에 수기로 더미 데이터처럼 작성하여 사용하기보다 외부 API 를 활용하여 실제 데이터를 사용하자.
- 직선거리가 아닌 실제 이동거리를 기준으로 소요시간을 제공하는 API 를 사용하여 클라이언트에게 전달하자.

### 📍 결정을 한 이유

- 외부 API 를 활용해보는 연습을 하고 싶었다.

### 📍 결과 & 배운 점

#### 서울 열린 데이터 광장 숙소 인허가 정보 API 사용

- 외부 API 를 사용시 @PostConstruct 어노테이션을 사용
![SmartSelectImage_2022-06-03-11-38-45](https://user-images.githubusercontent.com/47964708/171775939-5dcc6b4c-3487-4122-95d5-220c3bbf328e.png)

- 스프링 부트가 컨테이너 구축 및 빈 생성을 완료한 뒤 data.sql 을 실행하므로 숙소 데이터와 같은 서비스의 중심이 되는 핵심 데이터를 먼저 외부 API 를 사용하여 저장한 뒤 예약과 같은 종속적인 데이터를 data.sql 에 수기로 작성할 수 있습니다!

해당 X, Y 좌표는 중부 원점좌표로 위도, 경도로 변환이 필요! - 추후 작업 예정

#### 카카오 네비 API

- #### Request
  - ![2022-05-30_11 48 48](https://user-images.githubusercontent.com/47964708/171777315-0ef98a8d-579f-486a-a357-e14854cbb347.png)  

- #### Response
  - ![2022-05-30_11 48 39](https://user-images.githubusercontent.com/47964708/171777702-85e225c0-beb8-407c-bad2-8fcd153a7a49.png)  

출처: https://developers.kakao.com/docs/latest/ko/kakaonavi/rest-api

