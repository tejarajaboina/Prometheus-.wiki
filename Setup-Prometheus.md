# Steps to follow to install 

Before downloading prometheus lets follow pre-configuration steps:

create user 

```
sudo useradd --no-create-home --shell /bin/false prometheus

```
create a directories for Prometheus to save libraries and configuration files

```
sudo mkdir /etc/prometheus
sudo mkdir /var/lib/prometheus
```
add permissions to directory _/var/lib/prometheus_ User: _prometheus_ Group: _prometheus_
```
sudo chmod prometheus:prometheus /var/lib/prometheus
```

# Download Prometheus 

[download](https://prometheus.io/download/ 'just')
[download](https://prometheus.io/download/)


