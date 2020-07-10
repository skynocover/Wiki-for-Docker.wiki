# container

## flag參數

- -i 表示鍵盤輸入由container接手
- -t 表示container輸出到螢幕上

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

- -d 表示在背景執行
- 