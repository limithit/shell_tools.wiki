 elastalert-create-index --index elastalert_status --old-index

cd /root/elastalert-dingtalk-plugin ;  nohup elastalert --verbose --config config.yaml --rule rules/attack.yaml >>elastalert.log 2>&1 &

cat rules/attack.yaml
```
name: attack
type: frequency

#es_host: localhost
#es_port: 9200

index: logstash-alert-*
num_events: 5
timeframe:
  minutes: 60
filter:
- query:
    query_string:
      query: "Attack OR Injection OR CVE-"

realert:
  minutes: 1
query_key:
  - dest_ip
include:
  - alert.category
  - alert.signature
  - dest_ip
  - dest_port
  - src_ip
  - http.url

# (Required)
# The alert is use when a match is found
alert:
- "debug"
- "elastalert_modules.dingtalk_alert.DingTalkAlerter"

dingtalk_webhook: "https://oapi.dingtalk.com/robot/send?access_token=4de83820c35bb705.....d9bf1d51cbffeafa0dff75f9"
dingtalk_msgtype: "text"

```
 cat elastalert_modules/dingtalk_alert.py
```
#! /usr/bin/env python
# -*- coding: utf-8 -*-

import json
import requests
from elastalert.alerts import Alerter, DateTimeEncoder
from requests.exceptions import RequestException
from elastalert.util import EAException


class DingTalkAlerter(Alerter):
    
    required_options = frozenset(['dingtalk_webhook', 'dingtalk_msgtype'])

    def __init__(self, rule):
        super(DingTalkAlerter, self).__init__(rule)
        self.dingtalk_webhook_url = self.rule['dingtalk_webhook']
        self.dingtalk_msgtype = self.rule.get('dingtalk_msgtype', 'text')
        self.dingtalk_isAtAll = self.rule.get('dingtalk_isAtAll', False)
        self.digtalk_title = self.rule.get('dingtalk_title', '')

    def format_body(self, body):
        return body.encode('utf8')
    
    def alert(self, matches):
        headers = {
            "Content-Type": "application/json",
            "Accept": "application/json;charset=utf-8"
        }
        body = self.create_alert_body(matches)
        if  "Zmap" not in body and "Forbidden" not in body and "Hidden" not in body and "DROP" not in body and "Reputation" not in body and "Traffic" not in body:       
            payload = {
                "msgtype": self.dingtalk_msgtype,
                "text": {
                    "content": body
                    },
                "at": {
                    "isAtAll":False
                    }
            }
            try:
                response = requests.post(self.dingtalk_webhook_url, 
                    data=json.dumps(payload, cls=DateTimeEncoder),
                    headers=headers)
                response.raise_for_status()
            except RequestException as e:
                raise EAException("Error request to Dingtalk: {0}".format(str(e)))

    def get_info(self):
        return {
            "type": "dingtalk",
            "dingtalk_webhook": self.dingtalk_webhook_url
        }
        pass

```
 grep -v ^#  config.yaml |grep -v ^$
```
rules_folder: rules
run_every:
  minutes: 1
buffer_time:
  minutes: 15
es_host: localhost
es_port: 9200
writeback_index: elastalert_status
alert_time_limit:
  days: 2

```