
***
# Install suricata 
```
# yum install epel-release
# yum -y install gcc libpcap-devel pcre-devel libyaml-devel file-devel \
  zlib-devel jansson-devel nss-devel libcap-ng-devel libnet-devel tar make \
  libnetfilter_queue-devel lua-devel PyYAML libmaxminddb-devel rustc cargo \
  lz4-devel
# tar xzvf suricata-6.0.0.tar.gz
# cd suricata-6.0.0
# ./configure
# make
# make install
# make install-full
```
# start suricata
```
# /usr/local/bin/suricata -c /usr/local/etc/suricata/suricata.yaml -i eth0>> /dev/null 2>&1 &

```
# logstash 
```
# rpm -ihv elasticsearch-7.10.0-x86_64.rpm
# rpm -ihv logstash-7.10.0-x86_64.rpm
# rpm -ihv kibana-7.10.0-x86_64.rpm
# rpm -ihv evebox-latest-x86_64.rpm
# systemctl enable kibana
# systemctl enable elasticsearch
# systemctl enable logstash
# systemctl enable evebox
```
### create /etc/logstash/conf.d/suricata.conf  
```
cat > /etc/logstash/conf.d/suricata.conf <<EOF
input {
  file {
    path => ["/usr/local/var/log/suricata/*.json"]
    codec =>   json
    type => "SELKS"
  }
​
}
​
filter {
  if [type] == "SELKS" {
​
    date {
      match => [ "timestamp", "ISO8601" ]
    }
​
    ruby {
      code => "
        if event.get('[event_type]') == 'fileinfo'
          event.set('[fileinfo][type]', event.get('[fileinfo][magic]').to_s.split(',')[0])
        end
      "
    }
    ruby {
      code => "
        if event.get('[event_type]') == 'alert'
          sp = event.get('[alert][signature]').to_s.split(' group ')
          if (sp.length == 2) and /\A\d+\z/.match(sp[1])
            event.set('[alert][signature]', sp[0])
          end
        end
      "
     }
​
    metrics {
      meter => [ "eve_insert" ]
      add_tag => "metric"
      flush_interval => 30
    }
  }
​
 if [http] {
    useragent {
       source => "[http][http_user_agent]"
       target => "[http][user_agent]"
    }
  }
  if [src_ip]  {
    geoip {
      source => "src_ip"
      target => "geoip"
      #database => "/usr/share/GeoIP/GeoIPCity.dat"
      #add_field => [ "[geoip][coordinates]", "%{[geoip][longitude]}" ]
      #add_field => [ "[geoip][coordinates]", "%{[geoip][latitude]}"  ]
    }
  }                                                                                                                                                                                                                                                         
    if [dest_ip]  {                                                                                                                                                                                                                                         
    geoip {                                                                                                                                                                                                                                                 
      source => "dest_ip"                                                                                                                                                                                                                                   
      target => "geoip"                                                                                                                                                                                                                                     
      #database => "/usr/share/GeoIP/GeoIPCity.dat"                                                                                                                                                                                                         
      #add_field => [ "[geoip][coordinates]", "%{[geoip][longitude]}" ]                                                                                                                                                                                     
      #add_field => [ "[geoip][coordinates]", "%{[geoip][latitude]}"  ]                                                                                                                                                                                     
    }                                                                                                                                                                                                                                                       
  }                                                                                                                                                                                                                                                         
}                                                                                                                                                                                                                                                           
                                                                                                                                                                                                                                                            
output {                                                                                                                                                                                                                                                    
  if [event_type] and [event_type] != 'stats' {                                                                                                                                                                                                             
    elasticsearch {                                                                                                                                                                                                                                         
      hosts => "10.66.240.72:9200"                                                                                                                                                                                                                               
      index => "logstash-%{event_type}-%{+YYYY.MM.dd}"                                                                                                                                                                                                      
      template_overwrite => true                                                                                                                                                                                                                            
      template => "/etc/logstash/elasticsearch7-template.json"                                                                                                                                                                                              
    }                                                                                                                                                                                                                                                       
  } else {                                                                                                                                                                                                                                                  
    elasticsearch {                                                                                                                                                                                                                                         
      hosts => "10.66.240.72:9200"                                                                                                                                                                                                                               
      index => "logstash-%{+YYYY.MM.dd}"                                                                                                                                                                                                                    
      template_overwrite => true                                                                                                                                                                                                                            
      template => "/etc/logstash/elasticsearch7-template.json"                                                                                                                                                                                              
    }                                                                                                                                                                                                                                                       
  }                                                                                                                                                                                                                                                         
}
EOF                                            
```
```
# systemctl start elasticsearch
# chmod -R 777 /usr/local/var/log
# systemctl start logstash
# cp /etc/evebox/evebox.yaml.example /etc/eve/evebox.yaml
# systemctl start evebox 
# git clone https://github.com/StamusNetworks/KTS7.git
#  cp KTS7/es-template/elasticsearch7-template.json  /etc/logstash/
# cd KTS7/API-KIBANA7/
# curl -X POST "localhost:5601/api/saved_objects/_import" -H 'kbn-xsrf: true' --form file=@index-pattern.ndjson
# curl -X POST "localhost:5601/api/saved_objects/_import" -H 'kbn-xsrf: true' --form file=@search.ndjson
# curl -X POST "localhost:5601/api/saved_objects/_import" -H 'kbn-xsrf: true' --form file=@visualization.ndjson
# curl -X POST "localhost:5601/api/saved_objects/_import" -H 'kbn-xsrf: true' --form file=@dashboard.ndjson
# curl -X POST "localhost:5601/api/saved_objects/_import" -H 'kbn-xsrf: true' --form file=@query.ndjson
# service kibana restart
```
# evebox
```nginx
 server {
        listen       *:80;
        server_name  localhost;
        root         /usr/share/nginx/html;
       location / {
             proxy_set_header   Host    $host;
             proxy_set_header   X-Real-IP $remote_addr;
             proxy_set_header   REMOTE-HOST $remote_addr;
             proxy_set_header X-Forwarded-Proto https;
             proxy_set_header   X-Forwarded-For $proxy_add_x_forwarded_for;
             proxy_pass http://127.0.0.1:5636;
                }
  
    }
```

# create capture-filter.bpf 

```
cat > capture-filter.bpf <<EOF
not (host 40.73.xx.xx or 146.56.xx.xx or net 10.0.0.0/8 or port 9999)
EOF
```
```
/usr/local/bin/suricata -c /usr/local/etc/suricata/suricata.yaml  -i eth0 -F /usr/local/etc/suricata/capture-filter.bpf >> /dev/null 2>&1 &
```


# filebeat 
```
[root@filebeat]# cat suricata.yml 
filebeat.inputs:
- type: log
  paths:
    - /var/log/suricata/eve.json
  json.keys_under_root: true
  json.add_error_key: true

output.elasticsearch:
  hosts: ["10.66.240.72:9200"]
  index: "suricata-%{[event_type]}-%{+yyyy.MM.dd}"

setup.template.enabled: false
setup.ilm.enabled: false
```

Input Source | fields.service | Elasticsearch Index
-- | -- | --
ModSecurity logs | modsecurity | modsecurity-2025.08.18
Suricata logs | suricata | suricata-2025.08.18

## multi yml 
#### tips 

Since Filebeat's configuration is globally applied, the event_type field cannot be uniformly enabled. This field doesn't exist in ModSecurity logs, and only appears in Suricata logs. As a result, enabling it globally causes failures when writing to Elasticsearch.

 `/etc/filebeat/filebeat.yml`
 ```
filebeat.config.inputs:
  enabled: true        # #version <=8.19    ;version 9.12 remove
  path: /etc/filebeat/inputs.d/*.yml
  reload.enabled: true
  reload.period: 10s

output.elasticsearch:
  hosts: ["10.66.240.72:9200"]
  index: "%{[fields.service]}-%{+yyyy.MM.dd}"


setup.template.enabled: false
setup.ilm.enabled: false

 ```
 `/etc/filebeat/inputs.d/modsecurity.yml`
```
- type: log     # version <=8.19    ;version 9.12 is `type: filestream`
  enabled: true
  encoding: UTF-8
  paths: /var/log/modsec_audit.log
  json.keys_under_root: true
  json.overwrite_keys: true
  fields:
    service: modsecurity

```

 `/etc/filebeat/inputs.d/suricata.yml`
 ```
- type: log      #version <=8.19    ;version 9.12 is `type: filestream`
  paths:
    - /var/log/suricata/eve.json
  json.keys_under_root: true
  json.add_error_key: true
  fields:
    service: suricata

 ```
### filebeat.service
```
[Unit]
Description=Filebeat sends log files to Logstash or directly to Elasticsearch.
Documentation=https://www.elastic.co/products/beats/filebeat
Wants=network-online.target
After=network-online.target

[Service]
Type=simple
ExecStart=/usr/bin/filebeat -e -c /etc/filebeat/filebeat.yml
Restart=always

[Install]
WantedBy=multi-user.target
```




