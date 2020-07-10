# image

## 建立image

- 建立名為[dockerfile](#dockerfile)的文件

```docker
FROM node:8.16.1 #打包時自動抓取存在的image
RUN mkdir /src
COPY hello.js /src
CMD ["node","/src/hello.js"]
```

> docker image build -t mynode:v01 .   
建立image檔

## 修改image

修改container之後推進到image

> docker commit -m="has update" -a="runoob" e218edb10161 runoob/ubuntu:v2

-m 描述的文字
-a 作者
e218 container的id
runoob/ubuntu:v2: 要產生的image名稱

## dockerfile
```docker
FROM    centos:6.7
MAINTAINER      Fisher "fisher@sudops.com"

RUN     /bin/echo 'root:123456' |chpasswd
RUN     useradd runoob
RUN     /bin/echo 'runoob:123456' |chpasswd
RUN     /bin/echo -e "LANG=\"en_US.UTF-8\"" >/etc/default/local
EXPOSE  22
EXPOSE  80
CMD     /usr/sbin/sshd -D
```
### 指令

- FROM 選擇image
- RUN 執行與安裝指令

### build

> docker build -t runoob/centos:6.7 .

-t 指定要創建的image名稱
. 表示dockerfile所在位置