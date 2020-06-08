# Chapter 1 The romanserver test project 
* from [Yellavula](https://github.com/gmcyber/CapstoneDemo/wiki/references#1) - Building our first service - finding the Roman numeral
```bash
mkdir -p $GOPATH/src/github.com/gmcyber/CapstoneDemo/romanserver
touch $GOPATH/src/github.com/gmcyber/CapstoneDemo/romanserver/main.go
mkdir -p $GOPATH/src/github.com/gmcyber/CapstoneDemo/romanNumbers
```
Follow on with the instructions on the romansever and romanNumbers [source code](https://github.com/gmcyber/CapstoneDemo/tree/master/restful-exercises/src/github.com/gmcyber/CapstoneDemo)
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


# Chapter 2 Handling Routing for Our REST Services
* [Chapter 2 Code](https://github.com/gmcyber/CapstoneDemo/tree/master/restful-exercises/src/github.com/gmcyber/CapstoneDemo/chapter2)
## Basic Routing
![image](https://user-images.githubusercontent.com/37155987/82821000-46878100-9e71-11ea-8dc7-12198d4986b3.png)
## Custom Multiplexer
> Go is sensitive to where you put in your blocks { }, the opener should be at the end of the first line rather than on a line by itself.

![image](https://user-images.githubusercontent.com/37155987/82822069-28bb1b80-9e73-11ea-96cd-68fbf0664ce1.png)

## httprouter
```bash
go get github.com/julienschmidt/httprouter
```
> This example code may be vulnerable to traversal and command injection, explore later!
* [execService.go](https://github.com/gmcyber/CapstoneDemo/blob/master/restful-exercises/src/github.com/gmcyber/CapstoneDemo/chapter2/execService.go)

![image](https://user-images.githubusercontent.com/37155987/83404211-3a9f4000-a3d8-11ea-84e5-cd7aad905477.png)

## static server
* [static.go](https://github.com/gmcyber/CapstoneDemo/blob/master/restful-exercises/src/github.com/gmcyber/CapstoneDemo/chapter2/static.go)

## Gorilla Mux
```bash
champuser@go:~/CapstoneDemo$ pwd
/home/champuser/CapstoneDemo
champuser@go:~/CapstoneDemo$ export GOPATH=~/CapstoneDemo/restful-exercises/
champuser@go:~/CapstoneDemo$ PATH="$GOPATH/bin:$PATH"
champuser@go:~/CapstoneDemo$ go get -u github.com/gorilla/mux
```
* [gorillamux.go](https://github.com/gmcyber/CapstoneDemo/blob/master/restful-exercises/src/github.com/gmcyber/CapstoneDemo/chapter2/gorillamux.go)

![image](https://user-images.githubusercontent.com/37155987/83411580-878a1300-a3e6-11ea-899f-325f3018ec1e.png)

# Chapter 3, Middleware and RPC
* [city.go](https://github.com/gmcyber/CapstoneDemo/blob/master/restful-exercises/src/github.com/gmcyber/CapstoneDemo/chapter3/city.go)
![image](https://user-images.githubusercontent.com/37155987/84052202-3ea20380-a97e-11ea-9991-9e1303f1453e.png)

## Logging Example
```bash
~/CapstoneDemo/restful-exercises/setpaths.sh
go get "github.com/gorilla/handlers"
```
![image](https://user-images.githubusercontent.com/37155987/84054232-1667d400-a981-11ea-99ef-fc4eaa2aa4d4.png)

## net/rpc
* [rpc-server.go](https://github.com/gmcyber/CapstoneDemo/blob/master/restful-exercises/src/github.com/gmcyber/CapstoneDemo/chapter3/rpc-server.go)
* [rpc-client.go](https://github.com/gmcyber/CapstoneDemo/blob/master/restful-exercises/src/github.com/gmcyber/CapstoneDemo/chapter3/rpc-client.go)

## gorilla/rpc

# Chapter 4 Simplifying RESTful Services with Popular Go Frameworks
```bash
sudo apt-get install sqlite3 libsqlite3-dev
~/CapstoneDemo/restful-exercises/setpaths.sh 
go get github.com/emicklei/go-restful
```
* [basic-restful.go](https://github.com/gmcyber/CapstoneDemo/blob/master/restful-exercises/src/github.com/gmcyber/CapstoneDemo/chapter4/basic-restful.go)
![image](https://user-images.githubusercontent.com/37155987/84058197-df94bc80-a986-11ea-9330-ee9f80f1f75d.png)

## CRUD

```bash
~/CapstoneDemo/restful-exercises/setpaths.sh 
go get github.com/mattn/go-sqlite3
```

![image](https://user-images.githubusercontent.com/37155987/84060345-0b657180-a98a-11ea-9fd9-365a88d26c14.png)
* [crud.go](https://github.com/gmcyber/CapstoneDemo/blob/master/restful-exercises/src/github.com/gmcyber/CapstoneDemo/chapter4/crud.go)

```bash

champuser@go:~/CapstoneDemo/restful-exercises$ echo $GOPATH
/home/champuser/CapstoneDemo/restful-exercises
champuser@go:~/CapstoneDemo/restful-exercises$ go build github.com/gmcyber/dbutils
```