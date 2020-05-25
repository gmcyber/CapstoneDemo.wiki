> :bulb:  Here are some working notes and analysis that are associated with one of the issues in my project. This entire activity took around 2 hours.  When you brief your capstone advisor, you can quickly point to things like this to show your progress against tasks.
# Server
* Pop 20.04
# Install Go and Set the PATH
```bash
wget https://dl.google.com/go/go1.14.2.linux-amd64.tar.gz
sudo tar xf go1.14.2.linux-amd64.tar.gz -C /usr/local
ls -l /usr/local/go/
echo "export PATH=$PATH:/usr/local/go/bin" >> ~/.profile 
source ~/.profile 
go version
```
# Set the Go Path
```bash
export GOPATH=~/CapstoneDemo/restful-exercises/
go get -u -v github.com/gorilla/mux
```
* note the export is only good for this session and the ~/capstone directory.  The go get add the external package mux to the go path (pkg and src)

# Installation of supervisord
```bash
sudo apt install -y supervisor
```
* Create [/etc/supervisor/conf.d/goproject.conf](https://github.com/gmcyber/CapstoneDemo/blob/master/restful-exercises/goproject.conf)

```bash
sudo supervisorctl reread
sudo supervisorctl update
sudo supervisorctl 
```
> :bulb:  Apparently the book's author is running as root, need to figure how to do all of this with unprivileged user.  I've decided to restart my development environment manually rather than having a root account that does so automatically

* Need to install the Node Package manager
```bash
sudo apt install -y npm
sudo npm install gulp gulp-shell
```

# Handling Routing for Our REST Services