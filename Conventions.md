‼️ 컨벤션에 추가 혹은 수정할 내용이 생기면 먼저 논의한 후에 수정해주세요!

***

# 1. 네이밍
- 의도(기능이나 목적)를 분명히 드러낸다.
  - 이름이 길어지더라도 의미 전달의 명확성에 목적을 두어 작성한다.
  - 약어는 사용하지 않는다.
- 발음하기 쉬운 이름을 사용한다

## 1.1 코드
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

## 1.2 리소스
타입 | 컨벤션 | 예시
-- | -- | --
폴더 | kebab-case | order, intersection-observer
.ts, .js| lowerCamelCase | cartService.ts
.tsx | PascalCase | CartList.tsx
클래스, 타입 | PascalCase | Timer.ts, OrderDetail.ts
그 외 | kebab-case | home-logo.png, favicon.ico

# 2. 코드

## 2.1 함수
- **하나의 함수는 한 가지 작업만 해야 한다.**
  - try-catch 블록은 별도 함수로 작성하는 것이 좋다.
  - 오류 처리도 하나의 작업이다.
- 가능한 20줄 이내로 작성한다.
- 인수의 개수는 적을수록 이상적이다.
  - 인수가 2개를 초과할 때는 반드시 객체로 묶는다.
- **부수 효과를 일으키지 않는다.**
  - 외부 데이터를 직접 사용하지 않고 파라미터로 받아서 사용한다.
  - 순수 함수로 작성한다.
    ```ts
    // Bad
    function addItem(arr: number[], item: number): number[] {
      arr.push(item)
      return arr
    }

    // Good
    function addItem(arr: number[], item: number): number[] {
      return [...arr, item] 
    }
    ```
- 함수 표현식을 사용하며 화살표 함수를 사용한다.
  ```ts
  // Bad
  function fnName() {};
  [1,2,3].map(function(x){
      retrun {};
  })

  // Good
  const fnName = () => {};
  [1,2,3].map(x => x);
  ```
  바로 return 하는 경우
  ```ts
  // bad
  const foo = () => { return "bar"; }

  // good
  const foo = () => "bar";
  ```

## 2.2 블록문
- 한 줄 블록인 경우라도 { } 를 생략하지 않는다.
  ```ts
  // bad
  if (true) return 'hello'

  // good
  if (true) {
    return 'hello'
  }
  ```

## 2.3 주석
- 주석 사용은 최소화한다.
- 주석 처리한 코드는 pr 올리기 전에 삭제한다.
- 설명이 필요한 코드는 다시 작성한다.
- 가능: TODO 주석, JSDoc, ...

## 2.4 export
- barrel file을 사용한다.
- 컴포넌트 → export default
    ```jsx
    export default function Button() { ... }
    ```
    ```jsx
    import Button from '@/components/Button';
    ```
- 훅, 유틸, 상수, 타입 등 → named export
    ```jsx
    export function useDebounce(...) { ... }
    export function useThrottle(...) { ... }
    ```
    ```jsx
    import { useDebounce, useThrottle } from '@/hooks/useDebounce';
    ```

## 2.5 컴포넌트
- 하나의 파일에 하나의 컴포넌트만 작성한다.
- 함수 컴포넌트를 사용한다. 이때 화살표 함수는 사용하지 않는다.
  ```ts
  export default function MyPage() { ... }
  ```
- 가능하면 컴포넌트 안에 함수를 생성하지 않는다.
  - **컴포넌트는 어떻게 보일지만 신경쓰고, 훅은 어떻게 동작할지만 책임진다.**
- props
  - props 타입은 별도로 정의하며, 컴포넌트 위에 위치한다.
  - 컴포넌트 전체 props 객체는 복수형(props)으로 통일하고, 개별 속성은 camelCase로 작성한다.
  - 함수 내부에서가 아닌 파라미터에서 구조분해하여 사용한다.
  ```ts
  interface SomethingComponentProps {
    id: number
    name : string
  }

  export default function ChatAlertCount({ id, name }: SomethingComponentProps) {
    return ( ... )
  }
  ```

## 2.6 Typescript
- 타입을 정의할 때는 interface를 사용한다.
  - type을 사용해야 하는 경우는 예외로 한다. (예. union)

## 2.7 etc
- 인라인 CSS는 가급적 피한다.
- 아이콘은 png 말고 svg를 사용한다. ([heroicons](https://heroicons.com/))
  - svgr을 사용한다.
  ```jsx
  src/
   ├─ assets/ 
   │   ├─ icons/
   │   │   ├─ upload.svg
   │   │   ├─ close-circle.svg
   │   │   └─ ...
  ```

# 3. 브랜치
- Github Flow를 따른다.
  - main 브랜치: 항상 배포 가능한 상태
  - 기능 개발 / 수정 / 버그 수정 등은 새 브랜치에서 진행한다.
  - 문서는 main 브랜치에 바로 올린다.
- 브랜치 형식: `<타입>/<이슈번호>-<설명>`

### 브랜치 타입
유형 | 설명
-- | --
feature | 새로운 기능 개발
fix | 버그 수정
refactor | 코드 리팩토링
chore | 설정, 빌드, 문서 등 비기능 작업
style | 스타일, 포맷 수정

# 4. 커밋
- 깃모지를 사용한다.
- 커밋 형식: `타입: 제목 (#이슈번호)`
- 본문을 최대한 활용한다.
- 최소의 기능 단위로 세분화하여 커밋한다.

### 커밋 유형
커밋 유형 | 의미
-- | --
feature | 새로운 기능 추가, 컴포넌트 파일 생성
fix | 코드(버그) 또는 UI의 문제 해결
docs | 문서 수정
style | 코드 formatting, 세미콜론 누락, 코드 자체의 변경이 없는 경우 (엔터 쳐서 한줄 비우는 경우)
refactor | 코드 리팩토링
test | 테스트 코드, 리팩토링 테스트 코드 추가, 더미 데이터 사용시
chore | 패키지 매니저 수정, 그 외 기타 수정 ex) .gitignore
design | CSS 등 사용자 UI 디자인 변경 (tailwind 사용시)
types | 타입 및 인터페이스 정의
comment | 필요한 주석 추가 및 변경
rename | 파일 또는 폴더 명을 수정하거나 옮기는 작업만인 경우
delete | 파일을 삭제하는 작업만 수행한 경우
revert | 원래의 코드로 되돌리는 경우
init | 초기화 관련 작업

# 5. Pull Request 및 코드 리뷰
- PR 제목: `[타입]: 제목`
- 작고 명확하게 PR을 올린다.
  - 한 브랜치 내에서도 필요한 경우 작업을 나누어 PR을 올린다.
  - 가능한 하나의 PR에 코드 양이 300 줄이 넘지 않도록 한다.
- 코드 리뷰 시 팀 컨벤션을 잘 지켰는지 확인한다.
- '수고하셨습니다' 또는 'LGTM'는 지양한다.

***


> **단일 책임 원칙**
> - 하나의 클래스 또는 하나의 함수는 하나의 역할만 수행하도록 설계한다.
> - 수정할 때 다른 부분에 영향을 미치지 않게 한다.

> **폐쇄 개방 원칙**
> - 개체(클래스, 모듈, 함수 등등)는 확장에 대해 열려 있고 수정에 대해 닫혀 있어야 한다.
> - 기존 코드를 변경하지 않으면서 기능을 추가할 수 있도록 설계한다.
