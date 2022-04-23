#### 1. .env GANACHE_PRIVATEKEY에 문자열로 가나슈 첫번째 계정 privatekey등록

#### 2. [POST] localhost:4000/user/signup 요청하여 admin 계정 생성

#### 3. [POST] localhost:4000/contract/faucet 요청하여 admin계정에 1이더 받기

#### 4. [GET] localhost:4000/contract/getBalance 요청하여 admin계정 이더 잔액 확인

#### 5. [POST] localhost:4000/contract/deploy 요청하여 컨트랙트 배포

#### 6. [GET] localhost:4000/contract/balanceOf 에 조회하고자 하는 user_id와 컨트랙트 주소 body로 넣고 요청하여 wantit토큰 조회