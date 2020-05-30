# nginx

使用nginx搭建伺服器

## 全局設定檔

> docker container run nginx:stable-alpine cat /etc/nginx/nginx.conf

```c
user  nginx;
worker_processes  auto;

error_log  /var/log/nginx/error.log warn;
pid        /var/run/nginx.pid;


events {
    worker_connections  1024;
}


http {
    include       /etc/nginx/mime.types;
    default_type  application/octet-stream;

    log_format  main  '$remote_addr - $remote_user [$time_local] "$request" '
                      '$status $body_bytes_sent "$http_referer" '
                      '"$http_user_agent" "$http_x_forwarded_for"';

    access_log  /var/log/nginx/access.log  main;

    sendfile        on;
    #tcp_nopush     on;

    keepalive_timeout  65;

    #gzip  on;

    include /etc/nginx/conf.d/*.conf;
}
```

## 虛擬主機設定檔

> docker container run nginx:stable-alpine cat /etc/nginx/conf.d/default.conf

```c
server {
    listen       80;
    listen  [::]:80;
    server_name  localhost;

    #charset koi8-r;
    #access_log  /var/log/nginx/host.access.log  main;

    location / {
        root   /usr/share/nginx/html;
        index  index.html index.htm;
    }

    #error_page  404              /404.html;

    # redirect server error pages to the static page /50x.html
    #
    error_page   500 502 503 504  /50x.html;
    location = /50x.html {
        root   /usr/share/nginx/html;
    }

    # proxy the PHP scripts to Apache listening on 127.0.0.1:80
    #
    #location ~ \.php$ {
    #    proxy_pass   http://127.0.0.1;
    #}

    # pass the PHP scripts to FastCGI server listening on 127.0.0.1:9000
    #
    #location ~ \.php$ {
    #    root           html;
    #    fastcgi_pass   127.0.0.1:9000;
    #    fastcgi_index  index.php;
    #    fastcgi_param  SCRIPT_FILENAME  /scripts$fastcgi_script_name;
    #    include        fastcgi_params;
    #}

    # deny access to .htaccess files, if Apache's document root
    # concurs with nginx's one
    #
    #location ~ /\.ht {
    #    deny  all;
    #}
}
```

### 根目錄位置

/usr/share/nginx/html;

> docker container run nginx:stable-alpine ls -R -l /usr/share/nginx/html

-rw-r--r--    1 root     root           494 Apr 21 15:15 50x.html
-rw-r--r--    1 root     root           612 Apr 21 15:15 index.html

一個錯誤文件
一個index

## 啟動

> docker container run --name myweb -d -p 8088:80 nginx:stable-alpine

將本機的8088與container的80連接起來

> docker container ls

確認是否有成功開啟

```
CONTAINER ID        IMAGE                 COMMAND                  CREATED              STATUS              PORTS                  NAMES
375e4b6aac40        nginx:stable-alpine   "nginx -g 'daemon of…"   About a minute ago   Up About a minute   0.0.0.0:8088->80/tcp   myweb

```

> curl http://127.0.0.1:8088

確認是否有反應

> docker container stop myweb  
> docker container start myweb

可以直接關閉或開啟myweb

### 將本地目錄掛載

> docker container run --name myweb -d -p 8088:80 -v /home/ericwu/Documents/Wiki-for-Docker/nginx/:/usr/share/nginx/html:ro nginx:stable-alpine

:ro 表示唯獨

同時本地建立一個index.html 會自動去抓檔案