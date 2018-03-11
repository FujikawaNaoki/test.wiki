/etc/systemd/system/janus.service 作成
```
[Unit]
Description=Janus WebRTC gateway
After=network.target

[Service]
Type=simple
ExecStart=/opt/janus/bin/janus -o
Restart=on-abnormal
LimitNOFILE=65536

[Install]
WantedBy=multi-user.target
```
自動起動on
sudo systemctl enable janus
起動
sudo systemctl start janus
停止
sudo systemctl stop janus