EC2にSSHでログインできるところまでは省略

Dockerのインストール  （dnf: yumの後継）  
`
sudo dnf update -y
`

Dockerのバージョン確認  
`
docker version
`

※2026/01/20 時点の情報  
```
[ec2-user@ip-172-31-17-29 ~]$ docker version
Client:
 Version:           25.0.14
 API version:       1.44
 Go version:        go1.24.11
 Git commit:        0bab007
 Built:             Wed Dec 10 00:00:00 2025
 OS/Arch:           linux/amd64
 Context:           defaul
```

systemctl 起動＆確認まで  
```
sudo systemctl start docker
sudo systemctl enable docker
systemctl status docker
```

永続化用ディレクトリを作成、権限変更
```
sudo mkdir -p /srv/aidemo/aidemo01/{doc,log,db}
sudo mkdir -p /srv/aidemo/aidemo02/{doc,log,db}
sudo chown -R ec2-user:ec2-user /srv/aidemo
```

確認コマンド  
```
ls -al /srv/aidemo/aidemo01
ls -al /srv/aidemo/aidemo02
```





