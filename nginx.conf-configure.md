```nginx
user nginx;
worker_processes auto;
error_log /var/log/nginx/error.log;
pid /run/nginx.pid;
worker_rlimit_nofile   10240;
events {
    worker_connections 1024;
}

http {
    log_format  main  '$remote_addr - $remote_user [$time_local] "$request" '
                      '$status $body_bytes_sent "$http_referer" '
                      '"$http_user_agent" "$http_x_forwarded_for"';

    access_log  /var/log/nginx/access.log  main;

    modsecurity on;
    modsecurity_rules_file /etc/nginx/modsecurity/modsecurity.conf;
    sendfile            on;
    tcp_nopush          on;
    tcp_nodelay         on;
    keepalive_timeout   65;
    types_hash_max_size 4096;

    include             /etc/nginx/mime.types;
    default_type        application/octet-stream;
    server_tokens off;
    proxy_hide_header X-Powered-By;
    proxy_hide_header Server;
    proxy_set_header        Host $host;
    proxy_set_header        X-Real-IP $remote_addr;
    proxy_set_header   REMOTE-HOST $remote_addr;
    proxy_set_header        X-Forwarded-For $proxy_add_x_forwarded_for;

    server_names_hash_bucket_size 128;
    server {
        listen       80;
        listen       [::]:80;
        server_name  _;
       return 444;
    }

     upstream portal_server{
            server 10.1.0.131:80;
            server 10.1.0.132:80;
        }
   server {
          listen       80;
          server_name  workstation.xx.com workstation-static.xx.com;
          rewrite ^(.*)$  https://$host$1 permanent;
      }

        server {
        listen 443 ssl;
        server_name workstation.xx.com workstation-static.xx.com;
              ssl_certificate       cert/xx.com.pem;
              ssl_certificate_key   cert/xx.com.key;
              ssl_ciphers ECDHE-RSA-AES128-GCM-SHA256:ECDHE:ECDH:AES:HIGH:!NULL:!aNULL:!MD5:!ADH:!RC4;
              ssl_protocols TLSv1 TLSv1.1 TLSv1.2;
              ssl_prefer_server_ciphers on;
              ssl_session_timeout 5m;

          access_log /var/log/nginx/workstation_access.log;
          error_log /var/log/nginx/workstation_error.log;

              location = /favicon.ico {
                log_not_found   off;
                access_log off;
        }
              location /{
                client_max_body_size 100m;
                include options.conf;
                proxy_pass http://portal_server/;
                proxy_http_version 1.1;
        }
            location ~ .*login* {
            allow 192.168.0.0/16;
            deny all;
                include options.conf;
                proxy_pass http://portal_server/;
                proxy_http_version 1.1;
        }
                error_page 403 404  /403.html;
                location = /403.html{
                root /usr/share/nginx/html;
              }
                error_page 500  /500.html;
                location = /500.html{
                root /usr/share/nginx/html;
              }    
 }

```
options.conf
```nginx
if ($request_method = OPTIONS) {
                        set $all_hear "Content-Type,Accept,User-Agent,X-Requested-With,Cache-Control,Authorization,Host,Pragma,Access-Control-Request-Method,companycode,merchantcode,Origin,Sec-Fetch-Mode,Referer,Accept-Language,XSRF-TOKEN,Access-Control-Allow-Origin,Access-Control-Request-Headers,${http_access_control_request_headers}";
                        add_header 'Access-Control-Allow-Origin' $http_origin;
                        add_header Access-Control-Allow-Credentials true;
                        add_header 'Access-Control-Allow-Methods' '*';
                        add_header 'Access-Control-Allow-Headers' $all_hear;
			add_header 'Access-Control-Max-Age' 3600;
                        return 204;
                }

```