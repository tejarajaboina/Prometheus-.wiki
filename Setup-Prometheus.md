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

[download](https://prometheus.io/download/)

copy URL
```
wget https://github.com/prometheus/prometheus/releases/download/v2.29.0-rc.1/prometheus-2.29.0-rc.1.linux-amd64.tar.gz
```

untar file

```
tar -xvf prometheus-2.29.0-rc.1.linux-amd64.tar.gz
```

Lets have a look at list of file we have got 
```
ls
```
now its time to move files to required folders

```
sudo mv console* /etc/prometheus/
sudo mv prometheus.yaml /etc/prometheus/
```
Now give permissions

```
sudo chmod -R prometheus:prometheus /etc/prometheus/
```
lets move binary to binary of promethes and promtool(its used to test)
```
sudo mv prometheus /usr/local/bin/
sudo mv promtool /usr/local/bin/
```
give permissions to this folder as well

```
sudo chmod peometheus:prometheus /usr/local/bin/prom*
```

now lets run prometheus as a service

```
sudo vim /etc/systemd/system/prometheus.service
```
Add the following to file
```
[Unit]
Description=Prometheus
Wants=network-online.target
After=network-online.target

[Service]
User=prometheus
Group=prometheus
Type=simple
ExecStart=/usr/local/bin/prometheus \
    --config.file /etc/prometheus/prometheus.yml \
    --storage.tsdb.path /var/lib/prometheus/ \
    --web.console.templates=/etc/prometheus/consoles \
    --web.console.libraries=/etc/prometheus/console_libraries

[Install]
WantedBy=multi-user.target
```
Save and exit the file by pressing Escape followed by ```:wq```

Start Prometheus and make sure it automatically starts on boot
```
sudo systemctl start prometheus
```
```
sudo systemctl enable prometheus
```

Lets check status of service
```
sudo systemctl status prometheus
```
