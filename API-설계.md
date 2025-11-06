## 공용

### 네이밍
- boolean: `is/has/can` 접두사 강제
- 날짜: `~At` 접미사 강제
- 같은 개념은 프로젝트 전체 동일 용어 (create vs add 중 하나로 통일)

### 페이지네이션
**커서 기반 사용** (업계 표준)
- 파라미터: `cursor`, `limit` (또는 `first`, `after`)
- 응답: 데이터 + 다음 커서 + 더보기 여부

### 정렬
- 필드명 + 방향(asc/desc) 분리
- 복수 정렬 지원
- 기본값 명시

### 필터
- 범위: `{ min, max }` 또는 `{ gte, lte }`
- 복잡한 조건은 중첩 객체

### 에러
**RFC 7807 ProblemDetail**
- 필수: `type`, `title`, `status`, `detail`, `instance`
- 선택: `errors` 배열

### 날짜
- ISO 8601 UTC
- DateTime 타입 사용

---

## REST API

### 페이지네이션
- 파라미터: `?cursor=xyz&limit=20`
- 응답: `{ data: [...], nextCursor: "abc", hasNext: true }`

### 정렬
- `?sortBy=createdAt&sortOrder=desc`

### URL
**중첩 리소스**
- 최대 2단계

**액션**
- 리소스로 표현 불가시만 동사 허용
- `/users/:id/activate`

### 응답
**목록**: `data` + 페이지네이션 정보
**생성**: 201 + 리소스 (민감정보 제외)
**에러**: ProblemDetail

### 배치
- `/batch` 서픽스
- 성공/실패 개수 + 결과

---

## GraphQL

### 페이지네이션
**Relay Connection Specification**
```graphql
type UserConnection {
  edges: [UserEdge!]!
  pageInfo: PageInfo!
}

type UserEdge {
  node: User!
  cursor: String!
}

type PageInfo {
  hasNextPage: Boolean!
  endCursor: String
}
```
- 파라미터: `first`, `after`

### 정렬
- `orderBy: [{ field: "createdAt", order: DESC }]`

### 타입 네이밍
- Input: `{동사}{타입}Input`
- Connection: `{타입}Connection`
- Edge: `{타입}Edge`

### Input
- 생성/수정 분리 (생성은 필수, 수정은 선택)
- 중첩 피하기 - ID만

### 에러
**extensions** (기본) - `errors[].extensions`에 `code`, `field`
**Union** (타입 안정성) - `User | ValidationError`

### N+1
- DataLoader 강제

### 문서화
- `"""설명"""` 필수
- Input 제약사항 명시

### Deprecation
- `@deprecated(reason: "...")`
- 타입 삭제 금지