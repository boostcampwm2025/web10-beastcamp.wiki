# API Architecture

이 문서는 프로젝트의 마이크로서비스별 API 엔드포인트 명세를 기술합니다.

## 1. General API Server (`@backend/api-server`)
- **Port**: 3002
- **Description**: 공연, 공연장, 회차, 등급, 구역 정보 관리 및 KOPIS 연동을 담당합니다.

### KOPIS (공연예술통합전산망)
#### KOPIS 공연 데이터 수동 동기화
- **URL**: `/kopis/sync`
- **Method**: `POST`
- **Description**: KOPIS API를 호출하여 공연 데이터를 DB에 동기화합니다.
- **Request Body**:
  ```json
  {
    "start_date": "2026-02-01T10:00:00Z", // (Optional) 시작일 (ISO 8601, UTC)
    "end_date": "2026-02-01T12:00:00Z"   // (Optional) 종료일 (ISO 8601, UTC)
  }
  ```
- **Response**:
  - `200 OK`:
    ```json
    {
      "message": "KOPIS data sync completed"
    }
    ```

### 공연 (Performances)
#### 공연 생성
- **URL**: `/api/performances`
- **Method**: `POST`
- **Request Body**:
  ```json
  {
    "performance_name": "wave to earth - 사랑으로 0.3",
    "ticketing_date": "2026-01-01T13:00:00Z"
  }
  ```
- **Response**:
  - `201 Created`:
    ```json
    {
      "id": 1
    }
    ```

#### 최신 공연 목록 조회
- **URL**: `/api/performances`
- **Method**: `GET`
- **Query Parameters**:
  - `ticketing_after`: (Optional) 검색 기준 시간 (ISO 8601, UTC, Default: 현재 시간)
  - `limit`: (Optional) 조회 개수 (Default: 10)
- **Response**:
  - `200 OK`:
    ```json
    {
      "performances": [
        {
          "performance_id": 1,
          "performance_name": "wave to earth - 사랑으로 0.3",
          "poster_url": "https://example.com/poster.jpg",
          "ticketing_date": "2026-01-01T10:00:00.000Z",
          "platform": "nol-ticket",
          "platform_ticketing_url": null,
          "cast_info": "홍길동",
          "runtime": "120분",
          "age_limit": "만 7세 이상"
        }
      ]
    }
    ```

#### 공연 회차 생성
- **URL**: `/api/performances/:id/sessions`
- **Method**: `POST`
- **Parameters**:
  - `id`: 공연 ID
- **Request Body**:
  ```json
  {
    "sessionDate": "2026-01-14T19:00:00Z",
    "venue_id": 1
  }
  ```
- **Response**:
  - `201 Created`:
    ```json
    {
      "id": 1
    }
    ```

#### 공연 회차 조회
- **URL**: `/api/performances/:id/sessions`
- **Method**: `GET`
- **Parameters**:
  - `id`: 공연 ID
- **Response**:
  - `200 OK`:
    ```json
    [
      {
        "id": 1,
        "performanceId": 1,
        "venueId": 1,
        "sessionDate": "2026-01-14T19:00:00.000Z"
      }
    ]
    ```

### 회차 (Sessions)
#### 회차 등급 생성
- **URL**: `/api/sessions/:id/grades`
- **Method**: `POST`
- **Parameters**:
  - `id`: 회차 ID
- **Request Body**:
  ```json
  [
    { "name": "VIP", "price": 150000 },
    { "name": "R", "price": 120000 }
  ]
  ```
- **Response**:
  - `201 Created`

#### 회차 등급 조회
- **URL**: `/api/sessions/:id/grades`
- **Method**: `GET`
- **Parameters**:
  - `id`: 회차 ID
- **Response**:
  - `200 OK`:
    ```json
    [
      { "id": 1, "name": "VIP", "price": 150000 },
      { "id": 2, "name": "R", "price": 120000 }
    ]
    ```

#### 회차 구역 등급 매핑 할당
- **URL**: `/api/sessions/:id/block-grades`
- **Method**: `POST`
- **Parameters**:
  - `id`: 회차 ID
- **Request Body**:
  ```json
  [
    { "gradeId": 1, "blockIds": [1, 2] },
    { "gradeId": 2, "blockIds": [3, 4] }
  ]
  ```
- **Response**:
  - `201 Created`

#### 회차 구역 등급 매핑 조회
- **URL**: `/api/sessions/:id/block-grades`
- **Method**: `GET`
- **Parameters**:
  - `id`: 회차 ID
- **Response**:
  - `200 OK`:
    ```json
    [
      {
        "blockId": 1,
        "grade": { "id": 1, "name": "VIP", "price": 150000 }
      }
    ]
    ```

### 공연장 (Venues)
#### 공연장 생성
- **URL**: `/api/venues`
- **Method**: `POST`
- **Request Body**:
  ```json
  {
    "venue_name": "인천 남동 체육관",
    "block_map_url": "/static/svg/incheon_namdong_gymnasium.svg"
  }
  ```
- **Response**:
  - `201 Created`:
    ```json
    {
      "id": 1
    }
    ```

#### 공연장 구역 생성
- **URL**: `/api/venues/:id/blocks`
- **Method**: `POST`
- **Parameters**:
  - `id`: 공연장 ID
- **Request Body**:
  ```json
  {
    "blocks": [
      { "blockDataName": "A-1", "rowSize": 10, "colSize": 15 },
      { "blockDataName": "B-1", "rowSize": 10, "colSize": 15 }
    ]
  }
  ```
- **Response**:
  - `201 Created`

#### 공연장 목록 조회
- **URL**: `/api/venues`
- **Method**: `GET`
- **Response**:
  - `200 OK`:
    ```json
    {
      "venues": [
        {
          "id": 1,
          "venue_name": "인천 남동 체육관",
          "block_map_url": "/static/svg/incheon_namdong_gymnasium.svg"
        }
      ]
    }
    ```

#### 공연장 조회 (구역 포함)
- **URL**: `/api/venues/:id`
- **Method**: `GET`
- **Parameters**:
  - `id`: 공연장 ID
- **Response**:
  - `200 OK`:
    ```json
    {
      "id": 1,
      "venueName": "인천 남동 체육관",
      "blockMapUrl": "/static/svg/incheon_namdong_gymnasium.svg",
      "blocks": [
        { "id": 1, "blockDataName": "A-1", "rowSize": 10, "colSize": 15 }
      ]
    }
    ```

---

## 2. Queue API Server (`@queue-backend`)
- **Port**: 3003
- **Global Prefix**: `/api`
- **Description**: 대기열 관리, 순번 발급 및 Active Token 관리를 담당합니다.

### Queue
#### 대기열 등록 및 토큰 발급
- **URL**: `/api/queue/entries`
- **Method**: `POST`
- **Headers**:
  - `Cookie`: `waiting-token=...` (Optional, 재진입 시)
- **Response**:
  - `201 Created`:
    ```json
    {
      "userId": "uGxk5wTQ5VQw9Hqz",
      "position": 1
    }
    ```
  - **Set-Cookie**: `waiting-token={userId}; HttpOnly; Secure; SameSite=Strict`

#### 내 대기 순번 확인
- **URL**: `/api/queue/entries/me`
- **Method**: `GET`
- **Headers**:
  - `Cookie`: `waiting-token=...` (Required)
- **Response**:
  - `200 OK`:
    ```json
    {
      "position": 5, // 대기 중일 때 (토큰 발급 전)
      "token": "eyJhbGciOiJIUzI1Ni..." // 활성 상태일 때 (입장 가능)
    }
    ```

---

## 3. Ticket API Server (`@backend/ticket-server`)
- **Port**: 3001
- **Description**: 좌석 조회, 예약, Captcha 인증 등 핵심 예매 로직을 담당합니다.
- **Security**: 대부분의 API는 Queue Server에서 발급받은 Active Token(Bearer Token)이 필요합니다.

### Captcha
#### 보안 문자 이미지 요청
- **URL**: `/captcha`
- **Method**: `GET`
- **Response**:
  - `200 OK`: SVG 이미지 데이터
  - **Headers**:
    - `Content-Type`: `image/svg+xml`
    - `X-Captcha-Id`: `uuid-string` (검증 시 필요)

#### 보안 문자 검증
- **URL**: `/captcha/verify`
- **Method**: `POST`
- **Request Body**:
  ```json
  {
    "captchaId": "uuid-string",
    "userInput": "ABC1234"
  }
  ```
- **Response**:
  - `201 Created`:
    ```json
    {
      "success": true,
      "message": "보안 문자 검증 성공"
    }
    ```

### Reservation (예약)
#### 좌석 현황 조회
- **URL**: `/reservations`
- **Method**: `GET`
- **Headers**:
  - `Authorization`: `Bearer {ActiveToken}`
- **Query Parameters**:
  - `session_id`: 회차 ID
  - `block_id`: 구역 ID
- **Response**:
  - `200 OK`:
    ```json
    {
      "seats": [
        [true, false], // true: 예약됨, false: 빈 좌석
        [false, true]
      ]
    }
    ```

#### 공연 예약
- **URL**: `/reservations`
- **Method**: `POST`
- **Headers**:
  - `Authorization`: `Bearer {ActiveToken}`
- **Request Body**:
  ```json
  {
    "session_id": 1,
    "seats": [
      { "block_id": 1, "row": 1, "col": 5 }
    ]
  }
  ```
- **Response**:
  - `201 Created`:
    ```json
    {
      "rank": 123,
      "seats": [
        { "block_id": 1, "row": 1, "col": 5 }
      ]
    }
    ```
