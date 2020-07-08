# Wiki for Docker

- [imgae](#image)
- [container](#container)
- [停止與刪除](#停止與刪除)
- [ref](#ref)
  
----

## 基本操作

> docker help
> docker version

> docker run hello-world

自動下載並運行第一個docker(docker官方提供)

## image

- 列出所有鏡像

> docker image ls  
> docker images

- pull鏡像

> docker image pull node:8.16.1 //node:latest

- 修改tag名

> docker tag 819f53017d76 centos65:6.5

### 建立image

- 建立名為[dockerfile](dockerfile)的文件

```cmd
FROM node:8.16.1 #打包時自動抓取存在的image
RUN mkdir /src
COPY hello.js /src
CMD ["node","/src/hello.js"]
```

> docker image build -t mynode:v01 .  
建立image檔

> docker container run mynode:v01  
運行image檔案 #image名:tag名  
若:v01沒有打會自動使用latest

### 修改image

修改container之後推進到image

> docker commit -m="has update" -a="runoob" e218edb10161 runoob/ubuntu:v2

-m 描述的文字
-a 作者
e218 container的id
runoob/ubuntu:v2: 要產生的image名稱

----

## container

### 列出container

> docker container ls //列出正在運行  
> docker container ls -a //全數列出

### 執行命令行

> docker container run mygolang:v01 ls /etc/  
> docker container run mygolang:v01 go version

### 執行環境設定

- 在dockerfile內加入 ENTRYPOINT ["node"]

> docker container run mynode:v01 -v

會直接在node環境中執行-v  
如同docker container run mynode:v01 node -v

### flag參數

- -it 如果沒有-help就會執行entrypoint 及 cmd命令

> docker container run -it mynode:v01 -help

- -e 會直接執行後面的命令

> docker container run -it mynode:v01 -e "console.log('123')"

- -rm 表示運行後刪除container

> docker container run --rm -it python:3.6.10-alpine3.11

- -v 掛載本地的資料夾

> docker container run --rm -it -v /home/ericwu/Documents/Wiki-for-Docker/python/:/workfolder:ro python:3.6.10-alpine3.11 python /workfolder/main.py

- exec 可以直接使用安裝的linux

> docker exec -it webdb /bin/bash

exit 退出

----

## 停止與刪除

> docker rmi image_id  
> docker stop container_id  
> docker rm container_id

### 全數刪除

> docker stop $(docker ps -a -q)  
> docker rm $(docker ps -a -q)

## ref

[ref](https://blog.hellosanta.com.tw/網站設計/伺服器/教你一次學會安裝-docker-開始玩轉-container 容器世界)