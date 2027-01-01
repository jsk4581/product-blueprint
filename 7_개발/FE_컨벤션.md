# FE 컨벤션

위쪽은 어떤 스택에나 쓰는 규칙이며, 아래 `React를 쓴다면`은 예시이므로 다른 스택을 쓰면 지우거나 바꾼다.

### 네이밍

| 대상 | 규칙 | 예시 |
| --- | --- | --- |
| 변수·함수 | `camelCase` | `getUserInfo` |
| 컴포넌트 | `PascalCase` | `LoginPage` |
| 상수 | `UPPER_SNAKE_CASE` | `MAX_COUNT` |

- `data`, `a`처럼 뜻이 흐린 이름은 피한다.

### 코드

- 함수 하나는 역할 하나만 맡는다.
- 반복되는 로직은 함수로 분리한다.
- 조기 `return`으로 중첩을 줄인다.

```ts
// 전
function getUserName(user?: User) {
  if (user) {
    if (user.name) {
      return user.name;
    }
  }
  return '';
}

// 후
function getUserName(user?: User) {
  if (!user || !user.name) return '';
  return user.name;
}
```

### 주석

- 무엇이 아니라 왜를 적는다.

```ts
// 나쁨: 만 14세 미만인지 확인한다
// 좋음: 만 14세 미만은 별도 동의 절차가 필요하다
if (user.age < 14) return;
```

### 로그

- `console.log`는 커밋 전에 제거한다.
- 에러 확인은 `console.error`를 쓴다.

### 리뷰 체크리스트

- [ ] 브랜치·커밋·PR 제목이 컨벤션과 맞는다.
- [ ] 이슈와 작업 내용이 일치한다.
- [ ] 이름이 명확하다.
- [ ] 중복 코드가 없다.
- [ ] 불필요한 주석과 로그가 없다.
- [ ] 화면이 바뀌면 스크린샷이 첨부되어 있다.
- [ ] 책임이 분리되어 있다.
- [ ] 예외와 에러가 처리되어 있다.

### React를 쓴다면

| 폴더 | 역할 |
| --- | --- |
| `components` | 화면 표현 |
| `hooks` | 상태와 이벤트 로직 |
| `apis` | 서버 요청 |
| `utils` | 순수 함수 |

- 컴포넌트 파일 이름은 `LoginPage.tsx`처럼 컴포넌트 이름과 같게 한다.
- 상태를 쓰는 반복 로직은 훅(hook)으로 분리하고 이름은 `use`로 시작한다.
