## ✔️ 공통 Response 형태
```text
{
  "status": {Status Code},
  "message": {Message Details},
  "response": {Response Object}
}
```

## ✔️ 사용자 회원 가입 POST /users/signup
Request Body로 들어온 id와 password로 회원가입을 합니다. 요청이 성공적으로 서버에 전달되면 200 OK를 반환합니다. 요청 처리 중 발생한 오류는 위의 공통 Response 형태에 따라 응답의 status, message, response에 상세히 나타납니다.

### REQUEST BODY
| Key  | Value_Type |Description  |
|-------|-----------|-------------|
|id	|String|사용자 ID|
|password	|String|사용자 비밀번호|

### RESPONSE
| status | message | response |
| --- | --- | --- |
| 200 OK | 유저 회원 가입 성공 | null |
| 400 | 중복된 ID 입니다 | null |

## ✔️ 사용자 로그인 POST /users/login
Request Body로 들어온 id와 password로 로그인을 합니다. 요청이 성공적으로 서버에 전달되면 200 OK를 반환합니다. 요청 처리 중 발생한 오류는 위의 공통 Response 형태에 따라 응답의 status, message, response에 상세히 나타납니다.

### REQUEST BODY
| Key  | Value_Type |Description  |
|-------|-----------|-------------|
|id	|String|사용자 ID|
|password	|String|사용자 비밀번호|

### RESPONSE
| status | message | response |
| --- | --- | --- |
| 200 OK | 유저 로그인 성공 | { "user_id": int, "accessToken": String } |
| 404 | User not found with name : {id} | null |
| 400 | 잘못된 비밀번호 입니다. | null |

## ✔️ 사용자 소유 타이어 정보 저장 POST /tires
인증된 사용자만 호출이 가능합니다. Request Body로 들어온 id와 trimId으로 사용자 조회 & 자동차 정보 조회를 합니다. 요청이 성공적으로 서버에 전달되면 200 OK를 반환합니다. 요청 처리 중 발생한 오류는 위의 공통 Response 형태에 따라 응답의 status, message, response에 상세히 나타납니다.

### HEADERS
| Key  | Value |Description  |
|-------|-----------|-------------|
|X-AUTH-TOKEN	|{token}|사용자 로그인 시 응답으로 받은 accessToken 값|


### REQUEST BODY
| Key  | Value_Type |Description  |
|-------|-----------|-------------|
|id	|String|사용자 ID|
|trimId	|int|자동차 정보 조회 외부 API 요청 시 전달할 trimId 값|

### RESPONSE
| status | message | response | + 추가 설명 | 
| --- | --- | --- |--- |
| 200 OK | 사용자가 소유한 타이어 정보 저장 성공 | null | |
| 400 | 요청 값의 개수는 1개 이상 5개 이하여야 합니다. | null | |
| 400 | trimId: {trimId} 해당 자동차 정보를 조회할 수 없습니다. | null | |
| 400 | 해당 타이어 정보를 조회할 수 없습니다. | null |자동차 정보 조회 외부 API 응답 상태코드가 200이지만, 응답의 spec → driving → frontTire/rearTire 에서 타이어 정보를 찾을 수 없음 |
| 401 | Header에 유효한 Token이 없는 경우 |  | |

## ✔️사용자 소유 타이어 정보 조회 GET /users/{userName}/tires
인증된 사용자만 호출이 가능합니다. 주어진 사용자 ID(userName)로 해당 사용자가 소유한 타이어 정보를 조회합니다. 요청이 성공적으로 서버에 전달되면 200 OK를 반환합니다. 요청 처리 중 발생한 오류는 위의 공통 Response 형태에 따라 응답의 status, message, response에 상세히 나타납니다.

### REQUEST PARAMETERS
| Parameter  | Type |Description  |
|-------|-----------|-------------|
|userName	|String|회원 가입 시 사용한 id 값에 해당합니다. 해당 사용자의 타이어 정보를 조회합니다.|

### RESPONSE
| status | message | response |
| --- | --- | --- |
| 200 OK | 사용자가 소유한 타이어 정보 조회 성공 |※ 표 아래 내용 참고|
| 404 | User not found with name : {userName} | null |
| 401 | Header에 유효한 Token이 없는 경우 |  |

※ 사용자가 소유한 타이어 정보 조회 성공에 대한 response
```json
    {
      "id": Long,
      "width": int,
      "aspectRatio": int,
      "wheelDiameter": int
    },
    ...
```
