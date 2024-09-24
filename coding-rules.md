# 코드 작성 규칙(기본적으로 ESLint, Prettier 사용)

## 컴포넌트는 화살표 함수로 통일
- 모든 컴포넌트는 화살표 함수로 통일한다.

## 경로
    - 같은 폴더 : ./
    - 그 외 : @/

## 문장 종료
- 문장은 반드시 세미콜론을 사용하여 종료한다.

## 명명 규칙
- **상수**: 영문 대문자, 스네이크 표기법 사용
  - 예: `const NAME_ROLE;`
- **변수 및 함수**: 카멜케이스 사용
  - 예: 
    ```javascript
    const datas = [];
    const rName = /.*/;
    const onClick = () => {};
    const onChange = () => {};
    const isLoading = false;
    const getEnginList = () => {...}
    ```
- **컴포넌트명**: 파스칼 케이스 사용
  - 예: 
```PartyDetail.tsx
PaymentDetail.tsx
```

## 함수
- 함수는 함수 표현식을 사용하며, 화살표 함수를 사용한다.
  - **Bad**:
    ```javascript
    function fnName() {};
    [1,2,3].map(function(x){
      return {};
    });
    ```
  - **Good**:
    ```javascript
    const fnName = () => {};
    [1,2,3].map(x => x);
    ```


## 주석
- Comment Anchors를 사용하여 주석을 직관적으로 표시한다.

## 태그 네이밍
- 태그명은 길어질 수 있지만 의미 전달을 명확히 한다.
  - 전체 영역: `Container`
  - 영역의 묶음: `{Name}Area`
  - 의미 없는 태그: `<>`

```jsx
<Container>
  <ContentsArea>
    <Contents>...</Contents>
    <Contents>...</Contents>
  </ContentsArea>
</Container>
