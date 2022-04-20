
# Sequelize 기본 사용법
### 설치
`npm install --save-dev sequelize-cli`

### 초기화
`npx sequelize-cli init`

### Model(Table)
1. 생성 <br>
`npx sequelize-cli model:generate --name [이름] --attributes [속성]`
2. 실행 <br>
`npx sequelize-cli db:migrate` <br>
3. 삭제 <br>
`npx sequelize-cli db:migrate:undo` <br>
`npx sequelize-cli db:migrate:undo:all` <br>

### Seed(Data)
1. 생성 <br>
`npx sequelize-cli seed:generate --name [이름]` <br>
2. 실행 <br>
`npx sequelize-cli db:seed:all` <br>
3. 삭제 <br>
`npx sequelize-cli db:seed:undo` <br>
`npx sequelize-cli db:seed:undo:all` <br>


[공식문서](https://sequelize.org/docs/v6/other-topics/migrations/#creating-the-first-seed)