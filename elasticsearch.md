# Cluster Configuration
## node  es-01
```
cluster.name: my-application
node.name: es-01
node.master: true
node.data: true
path.data: /var/lib/elasticsearch
path.logs: /var/log/elasticsearch
network.host: 0.0.0.0
network.publish_host: 10.10.0.16
http.port: 9200
transport.tcp.port: 9300
discovery.seed_hosts: ["10.10.0.16:9300", "10.10.0.14:9300", "10.10.0.9:9300"]
cluster.initial_master_nodes: ["10.10.0.16"]
discovery.zen.ping_timeout: 120s
client.transport.ping_timeout: 60s
http.cors.enabled: true
http.cors.allow-origin: "*"
```
## node  es-02
```
cluster.name: my-application
node.name: es-02
node.master: false
node.data: true
path.data: /var/lib/elasticsearch
path.logs: /var/log/elasticsearch
network.host: 0.0.0.0
network.publish_host: 10.10.0.14
http.port: 9200
transport.tcp.port: 9300
discovery.seed_hosts: ["10.10.0.16:9300", "10.10.0.14:9300", "10.10.0.9:9300"]
cluster.initial_master_nodes: ["10.10.0.16"]
discovery.zen.ping_timeout: 120s
client.transport.ping_timeout: 60s
http.cors.enabled: true
http.cors.allow-origin: "*"
```
## node  es-03
```
cluster.name: my-application
node.name: es-03
node.master: false
node.data: true
path.data: /var/lib/elasticsearch
path.logs: /var/log/elasticsearch
network.host: 0.0.0.0
network.publish_host: 10.10.0.9
http.port: 9200
transport.tcp.port: 9300
discovery.seed_hosts: ["10.10.0.16:9300", "10.10.0.14:9300", "10.10.0.9:9300"]
cluster.initial_master_nodes: ["10.10.0.16"]
discovery.zen.ping_timeout: 120s
client.transport.ping_timeout: 60s
http.cors.enabled: true
http.cors.allow-origin: "*"
```
## clear history
### cat every-month.sh 
```
#!/bin/bash
set -x

nowyear=$(date +%Y)
year=$(date +%Y)
two=$(expr $year - 1)

zero=0
mon=$(date +%m)
one=$(expr $mon - 3)

if [ $one -lt 10 ]; then
        splice=$zero$one
else
        splice=$one
fi
if [ $mon -gt 3 ]; then
        curl -XDELETE 'http://localhost:9200/logstash*'$two'*'
fi
curl -XDELETE 'http://localhost:9200/logstash*'$nowyear'.'$splice'*'
```