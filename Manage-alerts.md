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
