## Syntax
- class 이름에서 합성어의 경우는 언더바를 사용한다. (ex. class_name)
- id값은 사용하지 않는다. (중첩 문제)
- 사용하지 않는 CSS 선택자는 제거한다.
---
## Nesting
- 너무 많은 선택자 중첩은 수정이 어려울 수 있으므로 주의한다.
- 되도록 4depth를 넘지 않도록 한다.
- BEM 방식으로 명시한다.
```html
<!-- Good -->
<div className="foo">
  <div className="foo__first">bar 1</div>
  <div className="foo__second">bar 2</div>
</div>

<!-- Bad -->
<div className="foo">
  <div className="first">bar 1</div>
  <div className="second">bar 2</div>
</div>
```
```scss
/* Good */
.foo {
  &__first {
    color: #000;
  }
  &__second {
    color: #000;
  }
}

/* Bad */
.foo {
  .first {
    color: #000;
  }
  .second {
    color: #000;
  }
}
```
---
## Vendor Prefix
- 벤더 프리픽스 프로퍼티는 일반 프로퍼티보다 나중에 선언한다.
```scss
/* Good */
.foo {
  box-sizing: border-box;
  -webkit-box-sizing: border-box;
}

/* Bad */
.foo {
  -webkit-box-sizing: border-box;
  box-sizing: border-box;
}
```
---
## Media Query
- 미디어 쿼리는 컴포넌트 단위로 분류하여 관련 규칙 뒤에 작성한다.
- 미디어 쿼리 사용 시 중복해서 선택자와 속성을 사용하지 않도록 주의한다.

### 기본 규칙
```scss
.foo-a {}
.foo-b {}
@media (min-width: 768px) {
  .foo-a {}
  .foo-b {}
}
```

### 주의사항
```scss
/* Good */
.foo {
  width: 100%;
  height: 200px;
  display: flex;
  gap: 20px;
  background: coral;
}
@media (min-width: 768px) {
  .foo {
    display: none; // 필요한 부분만 미디어 쿼리 내에서 변경
  }
}

/* Bad */
.foo {
  width: 100%;
  height: 200px;
  display: flex;
  gap: 20px;
  background: coral;
}
@media (min-width: 768px) {
  .foo {
    width: 100%;
    height: 200px;
    display: none;
    gap: 20px;
    background: coral;
  }
}
```
---
## Naming
- 네이밍은 접두사를 조합한 형태로 작성한다.
- 아래의 네이밍 레퍼런스를 참고한다.
### Naming Reference
```css
/* block: 전체 영역 묶음 (레이아웃 관련) */
&__block {}
```
```css
/* content: 실제 컨텐츠 영역 묶음 */
&__content {}
```
```css
/* title: 타이틀 */
&__title {}
```
```css
/* desc: 상세 내용 */
&__desc {}
```
```css
/* date: 날짜 */
&__date {}
```
```css
/* tab: 탭 메뉴 */
&__tab {}
```
```css
/* list: 리스트 */
&__list {}
```
```css
/* item: 리스트 내부 아이템 */
&__item {}
```