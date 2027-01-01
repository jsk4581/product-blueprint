# BE 컨벤션

위쪽은 어떤 스택에나 쓰는 규칙이며, 아래 `Spring Boot를 쓴다면`은 예시이므로 다른 스택을 쓰면 지우거나 바꾼다.

### 네이밍

| 대상 | 규칙 | 예시 |
| --- | --- | --- |
| 클래스 | `PascalCase` | `UserQueryService` |
| 메서드·변수 | `camelCase` | `getUser` |
| 상수 | `UPPER_SNAKE_CASE` | `MAX_RETRY_COUNT` |
| 엔티티 | 단수형 | `User` |
| 테이블 | 복수형 | `users` |
| 엔드포인트 | `kebab-case` | `/user-profiles` |
| DTO | `PascalCase` | `UpdateProfileRequest` |

- 언어의 관례가 다르면 그것을 따른다(예: Python은 함수와 변수에 `snake_case`).
- 메서드 동사는 생성 `create`, 조회 `get`, 수정 `update`, 삭제 `delete`를 쓴다.

### HTTP Method

| Method | 용도 |
| --- | --- |
| `GET` | 조회 |
| `POST` | 생성 |
| `PATCH` | 일부 수정 |
| `DELETE` | 삭제 |

- `PUT`은 되도록 쓰지 않는다.

### 계층과 객체

- 요청을 받는 계층, 비즈니스 로직, DB 접근을 나누고 한 방향으로만 부른다(Controller → Service → Repository).
- 트랜잭션은 서비스 계층에서 관리한다.
- 요청 값은 서버에서 검증한다.
- DB 객체를 그대로 응답하지 않고 DTO로 바꿔 보낸다.

### 응답 형식

- 모든 응답은 하나의 JSON 형식으로 보낸다(`isSuccess`(boolean), `code`, `message`, `data`).
- `data`가 없으면 생략한다.
- 생성·수정·삭제는 `id`만 돌려준다.

- 성공

```json
{"isSuccess": true, "code": "COMM_200", "message": "요청에 성공했습니다.", "data": {"id": 1}}
```

- 실패

```json
{"isSuccess": false, "code": "COMM_400", "message": "잘못된 요청입니다."}
```

### 에러 코드

- `도메인_상태코드` 형식(예: `AUTH_401`)으로 `enum` 한 곳에서 관리한다.
- 예외는 공통 핸들러 한 곳에서 처리한다.

| 코드 | 의미 |
| --- | --- |
| `COMM_400` | 잘못된 요청 |
| `COMM_401` | 인증 필요 |
| `COMM_403` | 권한 없음 |
| `COMM_404` | 자원 없음 |
| `COMM_500` | 서버 오류 |

### 로그

- 5xx는 `error`, 4xx는 `warn`으로 남긴다.

### Spring Boot를 쓴다면

```text
├── common/
│   ├── config/
│   ├── exception/
│   ├── response/
│   └── status/
└── domain/user/
    ├── controller/
    ├── service/
    ├── repository/
    ├── entity/
    ├── dto/
    │   ├── request/
    │   └── response/
    └── enums/
```

- `@Transactional`은 서비스 계층에 둔다.
- 요청 DTO는 `@Valid`로 검증한다.
- 엔티티에 `@Setter`를 쓰지 않고 Builder를 쓰며 기본 생성자는 `protected`로 둔다.
- DTO는 `record`로 만들고 파일 하나에 DTO 하나만 둔다.
- 공통 예외 핸들러는 `@RestControllerAdvice`로 만든다.
- 로그는 `@Slf4j`를 사용한다.
