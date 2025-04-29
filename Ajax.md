
　
# Ajax
- Asynchronous JavaScript And XML
- 자바스크립트를 이용해서 비동기적으로 서버와 데이터를 주고받는 기술
- 화면 전체를 새로고침하지 않고, 특정부분만 데이터를 받아와 보여줄 수있다.

　
## Ajax의 기본흐름
1. JS가 이벤트를 감지한다. (버튼 클릭 등)
2. 서버에 요청을 보낸다 (get,post 등)
3. 서버가 응답을 보낸다 (json,xml 등의 데이터로)
4. 받은 데이터로 화면의 일부만 업데이트 한다.

　
## Ajax로 요청보내는 방법
### 1.예전 방식 – XMLHttpRequest
```js
const xhr = new XMLHttpRequest();
xhr.open("GET", "/api/data");
xhr.onload = function() {
  if (xhr.status === 200) {
    console.log(xhr.responseText); // 여기서 DOM 업데이트 등 가능
  }
};
xhr.send();

```

　
## 2.요즘 방식 – fetch
```js
fetch("/api/data")
  .then((res) => res.json())
  .then((data) => {
    console.log(data); // 화면에 반영
  })
  .catch((err) => console.error("에러 발생", err));

```

　
## Ajax의 특징
- 비동기 / 요청 보내놓고 기다리지 않고 다음코드를 실행한다.
- 부분 갱신 / 전체 페이지 새로고침 하지않고, 필요한 부분만 업데이트 한다.
- 단점 / SEO에 불리하다

