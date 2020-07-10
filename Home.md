# Wiki for Docker

- [Wiki for Docker](#wiki-for-docker)
  - [基本操作](#基本操作)
  - [image](#image)
  - [container](#container)
    - [列出container](#列出container)
    - [執行命令行](#執行命令行)
    - [執行環境設定](#執行環境設定)
  - [停止與刪除](#停止與刪除)
    - [全數刪除](#全數刪除)
  - [ref](#ref)
  
----

## 基本操作

> docker help
> docker version

> docker run hello-world

自動下載並運行第一個docker(docker官方提供)

- ps 列出所有的container

## image

- 列出所有鏡像

> docker image ls  
> docker images

- pull鏡像

> docker image pull node:8.16.1

- 修改tag名

> docker tag 819f53017d76 centos65:6.5

- 運行image檔案 #image名:tag名  

> docker container run mynode:v01  

若:v01沒有打會自動使用latest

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

- exit 退出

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