Before you set up your Alertmanager routes, craft a test alert the triggers whenever more than 25% of our endpoints are down. Give it the following labels:

severity: critical
team: devops


Go to prometheus server
check prometheus.yaml
```
sudo vim /etc/prometheus/prometheus.yml
```
add rule file name in _prometheus.yaml_
```
rule_files:
  # - "first_rules.yml"
  # - "second_rules.yml"
  - "rules.yml"
```
we need to create same file in /etc/prometheus/ directory

```
sudo vim /etc/prometheus/rules.yml
```
## add rules :

```
groups:
  - name: uptime
    rules:
      - record: jobs:uptime:average:forethought
        expr: avg without (instance) (up{job="forethought"})
      - alert: ForethoughtapplicationDown
        expr: jobs:uptime:average:forethought < .75
        for: 30s
        labels:
          severity: critical
          team: devops
```

To apply chnages we need to restart prometheus service
```
sudo systemctl restart prometheus
```
check status after restarting service
```
sudo systemctl status prometheus
```
## Add Alert Manager changes

Now lets navagate to alertmanager yaml
```
sudo vim /etc/alertmanager/alertmanager.yml
```

Define the global settings:

global: resolve_timeout: 5m smtp_smarthost: 'localhost:25' smtp_from: 'prometheus'

Set up the backup route:

route: receiver: 'email_backup' group_by: 'alertname' group_wait: 10s group_interval: 10s repeat_interval: 1m

Set up the route for critical alerts:

route: receiver: 'email_backup' group_by: 'alertname' group_wait: 10s group_interval: 10s repeat_interval: 1m routes: - match: severity: 'critical' group_by: 'team' receiver: 'email_pager'

Set up the route for team alerts:

route: receiver: 'email_backup' group_by: 'alertname' group_wait: 10s group_interval: 10s repeat_interval: 1m routes: - match: severity: 'critical' group_by: 'team' receiver: 'email_pager' routes: - match: team: devops receiver: 'email_devops'

Create the receivers:

receivers:

name: 'email_backup' email_configs:
to: 'alerts@forethoughtapp.io'
name: 'email_pager' email_configs:
to: 'oncall@forethoughtapp.io'
name: 'email_devops' email_configs:
to: 'devops@forethoughtapp.io'

```
global:
  resolve_timeout: 5m
  smtp_smarthost: 'localhost:25'
  smtp_from: 'prometheus'
route:
  group_by: ['alertname']
  group_wait: 10s
  group_interval: 10s
  repeat_interval: 1h
  receiver: 'email_backup'
  routes:
    - match:
        severity: 'critical'
        group_by: ['team']
        receiver: 'email_pager'
        routes:
          - match:
              team: devops
            receiver: 'email_devops'
receivers:
- name: 'email_backup'
  email_configs:
    - to: 'alerts@forethoughtapp.io'

- name: 'email_pager'
    email_configs:
      - to: 'oncall@forethoughtapp.io'

- name: 'email_devops'
    email_configs:
      - to: 'devops@forethoughtapp.io'

inhibit_rules:
  - source_match:
      severity: 'critical'
    target_match:
      severity: 'warning'
    equal: ['alertname', 'dev', 'instance']
```
