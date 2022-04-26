### 기본
* `...Reducer.js` 파일에 액션 타입, 액션 생성 함수, 리듀서 함수를 하나로 묶음(Ducks 패턴)

### 파일 트리
```
.
├── App.jsx
├── modules // Redux 모듈
│   ├── index.js // rootReducer 설정
│   ├── initialState.js // 초기값
│   ├── tokenReducer.js
│   └── walletReducer.js
├── components
│   └── ...
└── pages
    └── ...
```

### 상태 사용 `useSelector`


```javascript
import { useSelector } from "react-redux";

function Mypage() {
  const accessToken = useSelector((state) => state.tokenReducer).token;

  return (
    ...
  );
}

export default Mypage;


```

### 상태 등록 `useDispatch`


```javascript
import { useDispatch } from "react-redux";

const WalletItem = memo(({ children, setAccessToken, disabled }) => {
  const dispatch = useDispatch();

  const connectWallet = async () => {
    axios({
        ...
      },
    }).then((res) => {
      dispatch(setAccessToken(res.data.accessToken));
    });
  };

  return (
    ...
  );
});

export default WalletItem;


```