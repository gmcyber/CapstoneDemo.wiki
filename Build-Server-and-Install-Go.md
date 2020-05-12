> :bulb:  Here are some working notes and analysis that are associated with one of the issues in my project. This entire activity took around 2 hours.  When you brief your capstone advisor, you can quickly point to things like this to show your progress against tasks.
# Server
* Ubuntu 18.04 Bionic
# Install Go and Set the PATH
```bash
wget https://dl.google.com/go/go1.14.2.linux-amd64.tar.gz
sudo tar xf go1.14.2.linux-amd64.tar.gz -C /usr/local
ls -l /usr/local/go/
echo "export PATH=$PATH:/usr/local/go/bin" >> ~/.profile 
source ~/.profile 
go version
```
# Set the go Path
```bash
deployer@ubuntu:~/capstone$ pwd
/home/deployer/capstone
deployer@ubuntu:~/capstone$ export GOPATH=~/CapstoneDemo/restful-exercises/
deployer@ubuntu:~/capstone$ go get -u -v github.com/gorilla/mux
github.com/gorilla/mux (download)
github.com/gorilla/mux
```
* note the export is only good for this session and the ~/capstone directory.  The go get add the external package mux to the go path (pkg and src)

# The romanserver test project 
* from [Yellavula](https://github.com/gmcyber/CapstoneDemo/wiki/references#1) - Building our first service - finding the Roman numeral
```bash
mkdir -p $GOPATH/src/github.com/gmcyber/CapstoneDemo/romanserver
touch $GOPATH/src/github.com/gmcyber/CapstoneDemo/romanserver/main.go
mkdir -p $GOPATH/src/github.com/gmcyber/CapstoneDemo/romanNumbers
```
Follow on with the instructions on the romansever and romanNumbers source code
![image](https://user-images.githubusercontent.com/37155987/81722977-2c50aa80-9450-11ea-832a-51110d7a99df.png)

```bash
go fmt github.com/gmcyber/CapstoneDemo/romanserver/
go install github.com/gmcyber/CapstoneDemo/romanserver/
$GOPATH/bin/romanserver
```
# Test out the application remotely
```bash
curl -X GET "http://192.168.229.171:8000/roman_number/5"
```
![image](https://user-images.githubusercontent.com/37155987/81723976-a59ccd00-9451-11ea-9697-ddaf23720d6b.png)
![image](https://user-images.githubusercontent.com/37155987/81726966-3fff0f80-9456-11ea-918d-f9467c136ceb.png)

