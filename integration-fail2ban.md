And add a section within /etc/fail2ban/jail.conf with:
```
[nginxno404]
enabled = true
port = http,https
filter = nginx-not-found
logpath  = /var/log/nginx/*access.log
bantime = 72h
findtime = 1h
logencoding=utf-8
maxretry = 5

[nginx-modsecurity]
enabled = true
port = http,https
filter = nginx-modsecurity
logpath = /var/log/nginx/*error.log
maxretry = 3
logencoding = utf-8
bantime = 72h
findtime = 1h

[nginx-naxsi]
enabled = true
port = http,https
filter = nginx-naxsi
logpath = /var/log/nginx/*error.log
maxretry = 6

[nginx-response-body]
enabled = true
port = http,https
filter = nginx-response-body
logpath  = /var/log/nginx/login.log
bantime = 72h
findtime = 1h
logencoding=utf-8
maxretry = 5
```
Very simple, create /etc/fail2ban/filter.d/nginx-naxsi.conf with:
```
[INCLUDES]
before = common.conf
[Definition]
failregex = NAXSI_FMT: ip=<HOST>&server=.*&uri=.*&learning=0
            NAXSI_FMT: ip=<HOST>.*&config=block
ignoreregex = NAXSI_FMT: ip=<HOST>.*&config=learning
```
Very simple, create /etc/fail2ban/filter.d/nginx-not-found.conf with:
```
[Definition]
#failregex = ^<HOST>.*"(GET|POST).*" (444|400) .*$
 failregex = ^<HOST>.*"(GET|POST).*" [45]\d\d .*$
#ignoreregex = 
 ignoreregex = /favicon.ico

```
Very simple, create /etc/fail2ban/filter.d/nginx-modsecurity.conf with:
```
# modsecurity v3.0.7
# Fail2Ban nginx-modsec filter

[INCLUDES]

before = common.conf

[Definition]

failregex = (?: \[client <HOST>\]) ModSecurity:\s+(?:\[(?:\w+ \"[^\"]*\"|[^\]]*)\]\s*)*Access denied with code [45]\d\d

#failregex = (?: \[client <HOST>\]) ModSecurity:\s+(?:\[(?:\w+ \"[^\"]*\"|[^\]]*)\]\s*)*Access denied with code 403

ignoreregex = 
```
`--add-module=ngx_http_response_body_module` According to the response body, prevent the account password from being cracked
```
nginx.conf
 http {
 log_format  main  escape=json '$remote_addr - $remote_user [$time_local] "$request" "$request_body"  "[$response_body]"'
                      '$status $body_bytes_sent "$http_referer" '
                      '"$http_user_agent" "$http_x_forwarded_for"';
...
location / {
                        set $flag 0;
                if ($document_uri ~* "login"){
                        set $flag "${flag}1";
                }
                if ($request_method = POST ) {
                        set $flag "${flag}2";
                 }
                  if ($flag = "012"){
                 access_log /var/log/nginx/login.log main;
                 }

}
....
}
```
```
nginx-respose-body.conf

[Definition]
  
failregex = ^<HOST>.*incorrect.*$
#failregex = ^<HOST>.*(007|001).*$
ignoreregex =
```
