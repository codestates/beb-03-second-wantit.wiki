### 기본
* `...Reducer.js` 파일에 액션 타입, 액션 생성 함수, 리듀서 함수를 하나로 묶음(Ducks 패턴)

### 파일 트리
```
.
├── App.jsx
├── index.css
├── index.jsx
├── modules
│   ├── index.js
│   ├── postUploadReducer.js
│   └── userReducer.js
└── pages
    ├── Loading.jsx
    ├── ...
    └── components
        ├── Comments.jsx
        └── ...
```

###  상태 구분
모듈명|내용|비고|
|------|---|---|
|`userReducer.js`|로그인 로그아웃 시 유저 상태 관리||
|`postUploadReducer.js`|포스트 업데이트 시 페이지 리렌더링|글쓰기 컴포넌트가 Header에 분리되어 따로 상태로 만듦|


### 상태 사용 `useSelector`

`userInfo`

```
{
    address: "0x0000000000000000000000000000000000000000"
    id: 1
    user_id: "admin"
}
```

```javascript
import { useSelector } from "react-redux";

const Post = () => {
  const userInfo = useSelector((state) => state.userReducer).data;
  // userInfo.id; > 1
  // userInfo.address; > "0x0000000000000000000000000000000000000000"
  // userInfo.user_id; > "admin"

  return (
    ...
  );
}

export default Post;


```

### 상태 등록 `useDispatch`


```javascript
import { useDispatch } from "react-redux";
import { setUser } from "../modules/userReducer";

export default function Login() {
  const dispatch = useDispatch();

  const login = () => {
    axios
      .post(..., ...)
      .then((res) => {
        if (res.data.message === "login") {
          dispatch(setUser(res.data.data));
          ...
        }
      })
      .catch((e) => {
        ...
      });
  };

  return (
    ...
  );
});

```