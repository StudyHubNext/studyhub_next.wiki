# Naming
- 의도(기능이나 목적)를 분명히 드러낸다.
  - 이름이 길어지더라도 의미 전달의 명확성에 목적을 두어 작성한다.
  - 약어는 사용하지 않는다.
- 발음하기 쉬운 이름을 사용한다

## 코드
타입 | 컨벤션 | 예시
-- | -- | --
상수 | SCREAMING_SNAKE_CASE | MAX_VALUE, API_URL
Boolean 변수 | is접두사 | isActive
일반 변수 | camelCase | userName, itemList
배열 | 복수형 | users, items
객체 | 단수형 | user, item
이벤트 핸들러 | handle 접두사 | handleSubmit
비동기 함수 | fetch 접두사 | fetchData
클래스, 타입 | PascalCase | class Timer { ... }, type OrderDetail { ... }
props | on | onClick

## 리소스
타입 | 컨벤션 | 예시
-- | -- | --
폴더 | kebab-case | order, intersection-observer
.ts, .js| lowerCamelCase | cartService.ts
.tsx | PascalCase | CartList.tsx
클래스, 타입 | PascalCase | Timer.ts, OrderDetail.ts
그 외 | kebab-case | home-logo.png, favicon.ico

