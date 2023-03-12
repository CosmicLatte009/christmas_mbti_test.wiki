## **1. 가상요소 작동 안될 때**

- `content:""` 속성 추가

- `display: inline-block` 혹은 `display: block` 속성 추가

## **2. list 줄바뀌어도 들여쓰기**

- 화면을 보면서 적절한 음수값을 적어주면 된다.

```css
text-indent: -20px
```

## **3. svg 색상 CSS에서 바꾸기**

- svg 코드에서 `style="fill:current";`로 설정하고 CSS에서 fill 색상 변경.

</br>

## **4. 모바일에서 hover가 적용되지 않을 때**

- 미디어 쿼리로 hover 기능 있는 기기와 없는 기기를 구분해서 hover 기능 있는 쪽에만 hover 효과 적용해주는 방식.

  단, hover 기능 없는 기기에는 아예 효과가 제거됨에 주의.

  ```css
  @media (hover: hover) and (poitner: fine) {
    요소:hover {속성: 속성값;}
    }
  ```

- hover 대신 active에 ripple 효과 애니메이션 주기

  ```css
  요소{
  background-position: center;
  transition: background 0.5s;
  }

  요소:active {
      background-color: map-get($colors, back);
      background-size: 100%;
      transition: background 0s;
      }
  ```