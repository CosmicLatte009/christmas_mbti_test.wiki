## **1. 데이터 개행마다 list로 바꾸기**

```javascript
const arrJealousy = (resultData.jealousyDesc || "").split("\n");
 return (
    <ul>
        {arrJealousy.map((item) => (
            <li key={item}>{item}</li>
            ))}
    </ul>
    )
```

- `split` 사용하여 `\n` 개행 단위로 데이터 끊어서 list로 렌더링.

</br>

## **2. 특정 number만큼 반복문 사용하고 싶을 때는 숫자를 배열로 바꿔서 사용하기**

```javascript
const N = 5;   // 길이 N을 5라고 가정
let arr = new Array(N).fill(0);
let arr2 = new Array(N).fill(0);

//프로젝트에서 쓰인 코드
const jealousyHearts = resultData.jealousyGuage;
	let jealousyHeartArr = new Array(jealousyHearts).fill(0);
```

</br>

## **3. React에서 페이지 이동 시 스크롤 맨 위로 오게 하기**

```javascript
useEffect(() => {
	window.scrollTo(0, 0);
}, []);
```

</br>

## **4. map에 고유한 key를 설정하라는 정확한 의미**

- '고유한 key'가 필요한 이유는 `map`으로 반복문 돌리는 리스트의 요소가 하나씩 구분되어야하기 때문이다. 때문에 고유한 데이터 그 자체가 필요한 것이지, 컴포넌트별로 key 이름이 겹치는건 괜찮다.

- id 사용하는 경우

  리스트에 고유한 id가 있는 경우에는 그대로 id 사용한다.

```javascript
{Data.map((item, index) => (
        <div key={item.id}>
            {item}
        </div>
	))
}
```

- index 사용하는 경우

  리스트에 고유한 id가 없는 경우(ex. 단순 배열)는 보통 index를 사용한다.

  리액트에서 key를 명시적으로 넣어주지 않으면 기본적으로 index값을 key값으로 사용한다.
  단, 아이템의 순서가 바뀔 수 있는 경우에는 index를 사용하는걸 권장하는 않는다.

```javascript
{arr.map((desc, index) => (
		<div key={index}>{desc}</div>
))}
```