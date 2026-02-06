# Database

## 1. 개요

본 프로젝트의 데이터베이스는 중고차 매물 데이터를 구조적으로 저장하고 분석에 활용하기 위해 관계형 모델 기반으로 설계되었다.

중고차 데이터는 차량의 **고정 제원 정보**와 매물마다 달라지는 **거래 정보**가 명확히 구분되는 도메인 특성을 가진다.  
따라서 데이터 중복을 최소화하고 분석 효율을 확보하기 위해 제원과 매물 정보를 분리하여 설계하였다.

또한 일부 매물에서만 존재하는 리스·렌트·할부 승계 정보는 선택적 데이터로 판단하여 별도 테이블로 분리하였다.

---

## 2. 데이터 모델 설계 원칙

데이터베이스 설계 시 다음 원칙을 적용하였다.

### 2.1 제원과 매물 정보 분리
- 차량 모델·세대·연료·변속기 등은 고정 정보
- 가격·주행거리·연식은 매물별 변동 정보
- 이를 분리하여 중복 저장 방지

### 2.2 선택적 속성 분리
- 리스 정보는 일부 매물에만 존재
- NULL 남발 방지를 위해 Lease 테이블 분리

### 2.3 정규화 기반 설계
- 제조사 → 차량제원 → 매물 구조
- 데이터 갱신 이상 방지

---

## 3. ERD 개요

전체 엔티티 관계 구조는 다음과 같다.

```
MAKERS
   │ 1
   │
   │ N
CAR_SPECS
   │ 1
   │
   │ N
USED_CARS
   │ 1
   │
   │ 0..1
LEASES
```

관계 요약:

- 제조사 1 : N 차량제원
- 차량제원 1 : N 매물
- 매물 1 : 0..1 리스

---

## 4. 엔티티 상세 정의

---

### 4.1 MAKERS (제조사)

차량을 생산하는 브랜드 정보를 관리한다.

| 컬럼명 | 타입 | 설명 |
|--------|------|------|
| maker_id | BIGINT PK | 제조사 ID |
| maker_name | STRING | 제조사명 |
| maker_origin | INT | 국산/수입 구분 |

maker_origin 값:

- 0 = 수입
- 1 = 국산

설계 목적:

- 브랜드 단위 분석 가능
- 제조사 필터링 지원

---

### 4.2 CAR_SPECS (차량 제원)

차량의 고정 스펙 정보를 관리한다.

| 컬럼명 | 타입 | 설명 |
|--------|------|------|
| car_spec_id | BIGINT PK | 차량 제원 ID |
| maker_id | BIGINT FK | 제조사 ID |
| model_name | STRING | 모델명 |
| generation_name | STRING | 세대명 |
| trim_name | STRING | 트림 |
| body_type | STRING | 차종 |
| fuel_type | STRING | 연료 |
| drivetrain_type | STRING | 구동방식 |
| transmission | INT | 변속기 |
| fuel_efficiency | FLOAT | 연비 |
| displacement_cc | INT | 배기량 |
| special_note | STRING | 특이사항 |

설계 목적:

- 동일 모델 매물 그룹화
- 옵션 영향 분석 기반 확보

---

### 4.3 USED_CARS (중고차 매물)

실제 거래되는 매물 정보를 관리한다.

| 컬럼명 | 타입 | 설명 |
|--------|------|------|
| used_car_id | BIGINT PK | 매물 ID |
| car_spec_id | BIGINT FK | 차량 제원 ID |
| price | INT | 가격 |
| mileage_km | INT | 주행거리 |
| car_age_months | INT | 차량 나이(개월) |
| color_name | STRING | 색상 |
| listing_url | STRING | 매물 URL |
| is_lease | INT | 리스 여부 |

is_lease 값:

- 0 = 일반 매물
- 1 = 리스/렌트/승계

설계 목적:

- 가격 분석 핵심 테이블
- 유사도 군집 구성 기준 데이터

---

### 4.4 LEASES (리스 정보)

리스·렌트·할부 승계 매물의 계약 정보를 관리한다.

| 컬럼명 | 타입 | 설명 |
|--------|------|------|
| lease_id | BIGINT PK | 리스 ID |
| used_car_id | BIGINT FK | 매물 ID |
| support_amount | INT | 승계 지원금 |
| monthly_rent_fee | INT | 월 리스료 |
| remaining_months | INT | 잔여 개월 |
| total_contract_months | INT | 총 계약 개월 |
| handling_fee | INT | 처리 수수료 |

특징:

- USED_CARS와 1:1 관계
- 선택적 존재

---

## 5. 논리 모델 (ERD 코드)

```
erDiagram
  MAKERS ||--o{ CAR_SPECS : has
  CAR_SPECS ||--o{ USED_CARS : listed_as
  USED_CARS ||--o| LEASES : may_have

  MAKERS {
    BIGINT maker_id PK
    STRING maker_name
    INT maker_origin
  }

  CAR_SPECS {
    BIGINT car_spec_id PK
    BIGINT maker_id FK
    STRING model_name
    STRING generation_name
    STRING trim_name
    STRING fuel_type
    STRING drivetrain_type
    INT transmission
    FLOAT fuel_efficiency
    INT displacement_cc
  }

  USED_CARS {
    BIGINT used_car_id PK
    BIGINT car_spec_id FK
    INT price
    INT mileage_km
    INT car_age_months
    STRING color_name
    STRING listing_url
    INT is_lease
  }

  LEASES {
    BIGINT lease_id PK
    BIGINT used_car_id FK
    INT support_amount
    INT monthly_rent_fee
    INT remaining_months
    INT total_contract_months
  }
```

---

## 6. 물리 모델 설계 특징

<img width="1789" height="910" alt="image" src="https://github.com/user-attachments/assets/c48b5b7d-1988-4fe8-ad0c-6d8e1c36483a" />


### 6.1 정규화 적용
- 제원 / 매물 분리
- 브랜드 분리

### 6.2 데이터 중복 최소화
- 동일 차량 제원 반복 저장 방지

### 6.3 조인 기반 분석 최적화
- 유사도 군집 구성
- 가격 비교 분석 효율 확보

---

## 7. 분석 활용 관점 설계 의의

본 DB 구조는 단순 저장 목적이 아닌 분석 수행을 전제로 설계되었다.

지원 분석:

- 동일 모델 가격 비교
- 감가 분석
- 군집 기반 기대가격 산출
- 대안 매물 탐색

---

## 8. 요약

본 데이터베이스는 다음 특징을 가진다.

- 제원 / 매물 정보 분리 구조
- 선택적 리스 정보 분리
- 정규화 기반 설계
- 분석 친화적 관계 구조

이를 통해 중고차 가격 비교 및 의사결정 지원 분석을 안정적으로 수행할 수 있다.
