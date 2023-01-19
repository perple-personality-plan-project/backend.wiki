# DB 설정 (Sequlize ORM)

1. 스키마 생성
- npx sequelize db:create --config ./config/config.js
2. 테이블 생성
- npx sequelize-cli migration:generate --name {테이블명}
3. 마이그레이션
- npx sequelize-cli db:migrate
