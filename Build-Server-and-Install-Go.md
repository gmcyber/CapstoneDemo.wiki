# Server
Ubuntu 18.04 Bionic
```bash
wget https://dl.google.com/go/go1.14.2.linux-amd64.tar.gz
sudo tar xf go1.14.2.linux-amd64.tar.gz -C /usr/local
ls -l /usr/local/go/
echo "export PATH=$PATH:/usr/local/go/bin" >> ~/.profile 
source ~/.profile 
go version
```
