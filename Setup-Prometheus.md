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


## Set Up Alertmanager
Still in the monitoring server, create the alertmanager system user:
```
sudo useradd --no-create-home --shell /bin/false alertmanager
```
Create the needed directories:
```
sudo mkdir /etc/alertmanager
```
Download Alertmanager:
```
cd /tmp/
wget "https://github.com/prometheus/alertmanager/releases/download/v0.16.1/alertmanager-0.16.1.linux-amd64.tar.gz"
```
Extract the files:
```
tar -xvf alertmanager-0.16.1.linux-amd64.tar.gz
cd alertmanager-0.16.1.linux-amd64/
```
Move the binaries:
```
sudo mv alertmanager /usr/local/bin/
sudo mv amtool /usr/local/bin/
```
Set the ownership of the binaries:
```
sudo chown -R alertmanager:alertmanager /usr/local/bin/alertmanager
sudo chown -R alertmanager:alertmanager /usr/local/bin/amtool
```
Move the configuration file into the /etc/alertmanager directory:
```
sudo mv alertmanager.yml /etc/alertmanager/
```
Set the ownership of the /etc/alertmanager directory:
```
sudo chown -R alertmanager:alertmanager /etc/alertmanager/
```
Create the alertmanager.service file for systemd:
```
sudo vim /etc/systemd/system/alertmanager.service
```
Add the following to the file:
```
[Unit]
Description=Alertmanager
Wants=network-online.target
After=network-online.target

[Service]
User=alertmanager
Group=alertmanager
Type=simple
WorkingDirectory=/etc/alertmanager/
ExecStart=/usr/local/bin/alertmanager \
    --config.file=/etc/alertmanager/alertmanager.yml

[Install]
WantedBy=multi-user.target
```
Save and exit the file by pressing Escape followed by ```:wq```

Stop Prometheus, change back to your main directory, and then update the Prometheus configuration file to use Alertmanager:
```
sudo systemctl stop prometheus
cd
sudo vim /etc/prometheus/prometheus.yml
```
Un-comment alertmanager, and change alertmanager to localhost (so it will look like the following):
```
alerting:
  alertmanagers:
    - static_configs:
      - targets:
        - localhost:9093
```
Save and exit the file by pressing Escape followed by :wq.

Reload systemd, and then start the prometheus and alertmanager services:
```
sudo systemctl daemon-reload
sudo systemctl start prometheus
sudo systemctl start alertmanager
```
Make sure alertmanager starts on boot:
```
sudo systemctl enable alertmanager
```