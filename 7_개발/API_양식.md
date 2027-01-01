# {{API 이름}}

`{{Method}} /api/{{경로}}`

### Header

```
Authorization: Bearer {accessToken}
```

### Query String

| 이름 | 필수 | 설명 | 기본값 |
| --- | --- | --- | --- |
| {{이름}} | {{O / X}} | {{설명}} | {{기본값}} |

### Request

```json
{{요청 예시}}
```

### Response

```json
{
  "isSuccess": true,
  "code": "{{코드}}",
  "message": "{{메시지}}",
  "data": {{응답 데이터}}
}
```

### Error

| 코드 | 상황 |
| --- | --- |
| {{코드}} | {{상황}} |
