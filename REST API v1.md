# REST API v1

# 개요

엑세스 토큰과 리프레시 토큰은 고려하지 않고 설계했습니다. 

# Authentication

## User Register

`POST /api/v1/auth/register` 

사용자를 등록합니다.

### Request

```jsx
{
	"name": "John Doe",
	"userId": "userId", 
	"password": "password"
}
```

| Name | Type | Required | Description |
| --- | --- | --- | --- |
| name | `string` | Yes | 사용자 이름 |
| userId | `string` | Yes | 아이디 |
| password | `string` | Yes | 비밀번호 |

### Response

#### SUCCESS (201 Created)

```jsx
{
	"name": "John Doe",
	"userId": "userId",
	"password": "password",
}
```

| Name | Type | Required | Description |
| --- | --- | --- | --- |
| name | `string` | Yes | 사용자 이름 |
| userId | `string` | Yes | 아이디 |
| password | `string` | Yes | 비밀번호 |

## User Login

`POST /api/v1/auth/login`

사용자가 로그인합니다.

### Request

```json
{
	"userId": "userId",
	"passwored": "password"
}
```

### Response

#### SUCCESS (200 OK)

```json
{
	"name": "John Doe",
	"userId": "userId",
	"password": "password",
}
```

## User Logout

`POST /api/v1/auth/logout`

사용자가 로그아웃합니다.

### Request

```json
{}
```

### Response

#### SUCCESS (204 No Content)

```json
{
	"name": "John Doe",
	"userId": "userId",
	"password": "password",
}
```

# Travel Planner

`POST /api/v1/travel-planner`

백엔드가 생성한 여행 계획을 받아옵니다.

### Request

#### Request Body

| Name | Type | Required | Description |
| --- | --- | --- | --- |
| area | `string` | Yes | 여행 지역 |
| startDate | `string` | Yes | 여행 시작일 |
| endDate | `string` | Yes | 여행 종료일 |
| destinations | `array<Destination>` | Yes | 여행지 목록 |

#### Destination

| Name | Type | Required | Description |
| --- | --- | --- | --- |
| keywords | `array<string>` | Yes | 키워드 |

```json
{
  "area": "서울",
  "startDate": "2026-07-07",
  "endDate": "2026-07-14",
	"destinations": [
		{
			"keywords": ["경복궁"]
		},
		{
			"keywords": ["피자 맛집"]
		}
	]
}
```

### Response

#### Success (200 OK)

```json
{
	"id": 1,
	"userId": 1,
	"destinations": [
		{
			"place": "경복궁",
			"date": "2026-07-08",
			"time": "14:30:00",
		},
		{
			"place": "남대문",
			"date": "2026-07-08",
			"time": "15:30:00",
		},
		{
			"place": "파파존스",
			"date": "...",
			"time": "...",
		},
		...
	]
}
```

| Name | Type | Required | Description |
| --- | --- | --- | --- |
| id | `integer` | Yes |  |
| userId | `string`  | Yes |  |
| destinations | `array<Destination>` | Yes |  |

#### Destination

| Name | Type | Required | Description |
| --- | --- | --- | --- |
| place | `string` | Yes |  |
| date | `string` | Yes |  |
| time | `string` | Yes |  |

## Changelog

### 2026-07-07

- 초안작성

### 2026-07-10

- 로그인, 로그아웃, 회원가입에 대한 상태코드 추가
