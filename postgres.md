# postgres

## 建立

> docker run --name webdb -p 5432:5432 -e POSTGRES_USER=test -e POSTGRES_PASSWORD=123456 -d postgres:13-alpine

## volume

> docker volume ls

建立在本地的資料,避免因為docker刪除而sql消失

## dpage/pgadmin4管理

> docker run --name pgadmin -p 8080:80 -e 'PGADMIN_DEFAULT_EMAIL=user' -e 'PGADMIN_DEFAULT_PASSWORD=123456' -d dpage/pgadmin4:4.22
