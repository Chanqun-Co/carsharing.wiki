## Product (상품)

| 한글명 | 영문명 | 설명 |
| --- | --- | --- |
| 유저 | user | - |
| 차량 모델 | car model | - |
| 색상 | color | - |
| 주행거리 | distance | - |
| 대여료 | rental fee | - |
| 차량번호 | license plate | - |
| 상태 | status | 상품이 생성되면 심사과정 상태부터 예약가능 여부 상태까지 표시한다. |
| 지역 | region | - |
| 설명 | description | - |
| 이미지 | image | - |

- 상태는 `REGISTERED`(등록), `REJECTED`(거절), `AVAILABLE`(예약 가능)과 `UNAVAILABLE`(예약 불가능)의 상태가 있다.
  - 관리자는 `REGISTERED` 상태를 `AVAILABLE`로 상태를 변경 가능하다.
  - 관리자는 `REGISTERED` 상태를 `REJECTED`로 상태를 변경 가능하다.
  - 호스트는 `AVAILABLE` 상태를 `UNAVAILABLE`로 상태를 변경 가능하다.
  - 호스트는 `UNAVAILABLE` 상태를 `AVAILABLE`로 상태를 변경 가능하다.

## Reservation (예약)

| 한글명 | 영문명 | 설명 |
| --- | --- | --- |
| 호스트 | host | - |
| 게스트 | guest | - |
| 상품 정보 | product | - |
| 일정 | Schedule | - |
| 상태 | status | - |
| 생성일시 | created at | - |

- Reservation은 체크아웃과 체크인의 시간차가 `2시간`이상이어야 한다.
- Reservation 객체를 통해 Schedule을 확인할 수 있다.

## User (유저)

| 한글명 | 영문명 | 설명 |
| --- | --- | --- |
| 이메일 | email | - |
| 이름 | first name | - |
| 성 | last name | - |
| 생일 | birthday | - |
| 상태 | status | - |
| 지역 | region | - |
| 생성일시 | created at | - |
| 권한 | role | - |

- 권한은 `HOST`(호스트), `GUEST`(게스트)가 있다.
  - 호스트는 상품을 등록할 수 있다.
  - 게스트는 상품을 예약할 수 있다.

## Schedule (일정)

| 한글명 | 영문명 | 설명 |
| ------ | ------ | ---- |
| 상품 정보 | product | - |
| 예약 | reservation | - |
| 시작 시간| startTime | - |
| 끝 시간| endTime | - |
| 타입 | type | 일정의 종류를 표시한다. |
| 생성일시 | created at | - |

- 타입은 `RESERVED`(예약됨)와 `BLOCKED`(제한됨) 타입이 있다.
  - 게스트가 예약을 하면 `RESERVED`타입의 일정이 생성된다.
  - 호스트가 상품에 대해 예약 불가 일자를 지정함으로써 `BLOCKED`타입의 일정이 생성된다.

