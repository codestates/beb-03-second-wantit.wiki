### 의존성
```
npm install redux-persist
```


### 파일 트리
```javascript
.
├── App.jsx
├── index.jsx // configureStore를 import 해 Provider, PersisteGate 요소로 루트 엘리먼트 래핑
└── modules
    ├── configureStore.js // redux-persist에서 모듈을 사용해 store 및 persistor 생성
    ├── index.js
    ├── postUploadReducer.js
    └── userReducer.js
```

### `configureStore.js`
```javascript
import { createStore } from "redux";
import { persistStore, persistReducer } from "redux-persist";
import storage from "redux-persist/lib/storage";

import rootReducer from "./index.js";

const persistConfig = {
  key: "root",
  storage,
};

const persistedReducer = persistReducer(persistConfig, rootReducer);

export default () => {
  let store = createStore(persistedReducer);
  let persistor = persistStore(store);
  return { store, persistor };
};
```

### `index.jsx`
```javascript
import React from "react";
import ReactDOM from "react-dom/client";
import "./index.css";
import App from "./App";
import { BrowserRouter } from "react-router-dom";
import Loading from "./pages/Loading";
import { Provider } from "react-redux";
import { PersistGate } from "redux-persist/lib/integration/react";
import configureStore from "./modules/configureStore.js";

const root = ReactDOM.createRoot(document.getElementById("root"));

const { store, persistor } = configureStore();

root.render(
  <Provider store={store}>
    <PersistGate loading={<Loading />} persistor={persistor}>
      <React.StrictMode>
        <BrowserRouter>
          <App />
        </BrowserRouter>
      </React.StrictMode>
    </PersistGate>
  </Provider>
);

```

### 참조
https://www.npmjs.com/package/redux-persist