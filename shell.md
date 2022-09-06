```
tcpdump -i eth0 -s 0 -l -w - dst port 3306 | strings | egrep -i 'SELECT|UPDATE|DELETE|INSERT|SET|COMMIT|ROLLBACK|CREATE|DROP|ALTER|CALL'

tshark -i eth0 -n -f 'tcp dst port 3306' -R 'mysql.query' -T fields -e mysql.query

tshark -n -T fields -e dns.qry.name src port 53

tshark -i enp5s2 -n -T fields -e dns.qry.name src port 53 and host 10.66.240.6

tshark -s 512 -i eth0 -n -f 'tcp dst port 80 ' -Y 'http.host and http.request.uri' -T fields -e http.host -e http.request.uri -l | tr -d '\t'

tcpdump -i eth1 -l -s 0 -w - dst port 80 | strings | grep -i user-agent | grep -i -E 'bot|crawler|slurp|spider'

find /var/log/ -newermt "2022-2-15 15:00:00" ! -newermt "2022-2-15 17:00:00" -type f -print 

sed -n '/Aug\/2022:10:00:[0-9][0-9]/,/Aug\/2022:10:35:[0-9[0-9/p' access.log >10-00-40.log

netstat -nat |awk '{print $6}'|sort|uniq -c|sort -rn

```