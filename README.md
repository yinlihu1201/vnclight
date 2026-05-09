# 操作步骤

该项目需要使用nginx作为代理

提供了一个解压即用的nginx： nginx-1.23.1.zip

# nginx.conf 配置如下

若是遇到需要token，Authorization之类的需要增加相关的Header信息

```
#user  root;
worker_processes  auto;

#error_log  /var/log/nginx/error.log notice;
#pid        /var/run/nginx.pid;

events {
    worker_connections  1024;
}

http {
    #include       /etc/nginx/mime.types;
    include       mime.types;
    
    default_type  application/octet-stream;
    
    resolver 223.5.5.5 114.114.114.114 valid=300s;
    resolver_timeout 5s;

    map $time_iso8601 $logdate {
        '~^(?<ymd>\d{4}-\d{2}-\d{2})' $ymd;
        default    'date-not-found';
    }

    log_format  main  '$remote_addr - $remote_user [$time_local] "$request" '
                      '$status $body_bytes_sent "$http_referer" '
                      '"$http_user_agent" "$http_x_forwarded_for"';
    #access_log /var/log/nginx/access-$logdate.log main;

    sendfile        on;
    #tcp_nopush     on;
    keepalive_timeout  65;
    client_max_body_size 1024000M;
    #gzip  on;
    map $http_upgrade $connection_upgrade {
        default upgrade;
        ''      close;
    }
    
    
    server {
        #listen 80;# 监听80端口
        listen 443 ssl; #侦听443端口，用于SSL
        ssl_certificate nginx.crt;
        ssl_certificate_key nginx.key;
        ssl_session_timeout 5m;
        ssl_protocols TLSv1 TLSv1.1 TLSv1.2;
        ssl_ciphers ECDHE-RSA-AES128-GCM-SHA256:HIGH:!aNULL:!MD5:!RC4:!DHE;
        ssl_prefer_server_ciphers on;

        location / {
            
            index index.html inde.htm;
            try_files $uri $uri/ /index.html;
        }

        location /apis/ {
            # 关键：WebSocket 代理
            proxy_pass https://10.200.9.249:6443/apis/;
            proxy_http_version 1.1;
            
            # WebSocket 升级头
            proxy_set_header Upgrade $http_upgrade;
            proxy_set_header Connection "upgrade";
            
            # 注入 K8s 认证 Token
            proxy_set_header Authorization "Bearer eyJhbGciOiJSUzI1NiIsImtpZCI6InN6aFhSOUJHWlU3dEx0d195R1hkVThHRXpwR05aSTB6QUFyaXRWa19NSEkifQ.eyJhdWQiOlsiaHR0cHM6Ly9rdWJlcm5ldGVzLmRlZmF1bHQuc3ZjLmNsdXN0ZXIubG9jYWwiLCJrM3MiXSwiZXhwIjoxODA5Nzc2MTcwLCJpYXQiOjE3NzgyNDAxNzAsImlzcyI6Imh0dHBzOi8va3ViZXJuZXRlcy5kZWZhdWx0LnN2Yy5jbHVzdGVyLmxvY2FsIiwianRpIjoiNTUzZTk5OTEtNTI3Ny00OTNjLTg1NjktODc4YjAxYjk0OTc0Iiwia3ViZXJuZXRlcy5pbyI6eyJuYW1lc3BhY2UiOiJkZWZhdWx0Iiwic2VydmljZWFjY291bnQiOnsibmFtZSI6InZuYy12aWV3ZXIiLCJ1aWQiOiJhNzA5OTY1ZC0xNWVjLTRmZjMtYTg2ZC00MzExYTA4YzEwNmEifX0sIm5iZiI6MTc3ODI0MDE3MCwic3ViIjoic3lzdGVtOnNlcnZpY2VhY2NvdW50OmRlZmF1bHQ6dm5jLXZpZXdlciJ9.j7frEBbuVKlu9DeJ7C8u7i0dii9X0DKWErdOJHtuVKbqlUUQh_C0hcPmTsc3bmflrVzPQ_tcQEuEK-gxbS5MrKYYapW8pWJWfu8OUMMcc9sWtVv9mxLUMMkQKv9O9GfrWqDAh6IE3AjDkucSkXPPnFVGSrkmWpVsPNbf_P8Au5rAmXaqT4PTHu-p6CE5PXSaulIX95Oy0CKOIui1ci7I7PRI8YA-MNV1HW5H_gzvdpmS9QZfAvY1N9gic5-gzLdWL1GXMXc1y3W72XvJwue4OoJ-Qc6Bgi7ub_lTFQmATFPKh8HscmTFeJUM-CHuN0JEL64UDPDymrC29G_dwHJGhA";
            
            # 保留原始 Host 和必要头
            proxy_set_header Host $host;
            proxy_set_header X-Real-IP $remote_addr;
            
            # 忽略 K8s API 自签名证书（如果是自签的）
            proxy_ssl_verify off;
            
            # 超时设置
            proxy_read_timeout 86400;
            proxy_send_timeout 86400;
        }
    }
}

```

# 注意

ws的使用http，wss的时候https，或者直接改nginx.conf配置，直接通过后台代理

最终的访问地址：192.168.100.105是你本地的IP

wss://192.168.100.105/apis/subresources.kubevirt.io/v1/namespaces/default/virtualmachineinstances/dbp-08c3094d-c86a-4a99-aecc-3043592cac02/vnc