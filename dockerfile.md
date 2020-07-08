# dockerfile

FROM    centos:6.7
MAINTAINER      Fisher "fisher@sudops.com"

RUN     /bin/echo 'root:123456' |chpasswd
RUN     useradd runoob
RUN     /bin/echo 'runoob:123456' |chpasswd
RUN     /bin/echo -e "LANG=\"en_US.UTF-8\"" >/etc/default/local
EXPOSE  22
EXPOSE  80
CMD     /usr/sbin/sshd -D

## 指令

- FROM 選擇image
- RUN 執行與安裝指令

## build

> docker build -t runoob/centos:6.7 .

-t 指定要創建的image名稱
. 表示dockerfile所在位置