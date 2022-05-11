* Tải phiên bản mới nhất của Prometheus tại https://prometheus.io/download/

Hoặc có thể copy/paste dòng lệnh bên dưới cho phiên bản prometheus-2.34.

`wget https://github.com/prometheus/prometheus/releases/download/v2.34.0/prometheus-2.34.0.linux-amd64.tar.gz`

* Giải nén.

`tar xvfz prometheus-2.34.0.linux-amd64.tar.gz`

* CD vào thư mục

`cd prometheus-2.34.0.linux-amd64`

* Chạy lệnh bên dưới

`./prometheus --config.file=prometheus.yml`

Vào địa chỉ http://localhost:9090 sẽ thấy Prometheus đang chạy

* Copy file vào thư mục bin

`cp -r . /usr/local/bin/prometheus`

Tạo 1 file mới gọi là prometheus.service

`sudo nano /etc/systemd/system/prometheus.service`

`[Unit]
Description=Prometheus Service
After=network.target

[Service]
Type=simple
ExecStart=/usr/local/bin/prometheus/prometheus --config.file=/usr/local/bin/prometheus/prometheus.yml

[Install]
WantedBy=multi-user.target`