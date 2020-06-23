Create an Elastic IP and associate it with a new Ubuntu 18 Instance
* Instance:  i-01c66a04ec84d9d69 (covid-gym)
* Elastic IP: 34.231.185.79
* Domain Name is covid-gym.com, registered with godaddy
* Create a hosted zone in ec2 for covid-gym.com
  * Add A records for go.covid-gym.com, covid-gym.com and www.covid-gym.com that point to 34.231.185.79

On Go daddy, change the DNS to use those from Amazon
<pre>
ns-1990.awsdns-56.co.uk.
ns-226.awsdns-28.com.
ns-1138.awsdns-14.org.
ns-671.awsdns-19.net.
</pre>
![image](https://user-images.githubusercontent.com/37155987/84142588-0dc7da00-aa23-11ea-90d8-8418db930c18.png)
![image](https://user-images.githubusercontent.com/37155987/84142703-410a6900-aa23-11ea-908e-a8ebbec361d5.png)
* Try logging in to the ec2 instance using ssh keys and hostname
```bash
ssh ubuntu@go.covid-gym.com -i Desktop/aws-keys/redacted.pem
```

# Install Go
* Reference
  * https://www.digitalocean.com/community/tutorials/how-to-deploy-a-go-web-application-using-nginx-on-ubuntu-18-04
```bash
curl -O https://dl.google.com/go/go1.14.4.linux-amd64.tar.gz
sha256sum go1.14.4.linux-amd64.tar.gz 
sudo tar xf go1.14.4.linux-amd64.tar.gz -C /usr/local/
sudo chown -R root:root /usr/local/go
/usr/local/go/bin/go version
```
# Go User and Profile
```bash
sudo adduser go --disabled-password
sudo su - go
mkdir go-web
echo "export GOPATH=$HOME/go-web" >> .profile 
echo "PATH=$PATH:/usr/local/go/bin:$GOPATH/bin" >> .profile 
source .profile 
echo $PATH
echo $GOPATH
go version
```

# Go Source Tree and Test
```bash
mkdir -p $GOPATH/{bin,src}
```
![image](https://user-images.githubusercontent.com/37155987/84150111-669d6f80-aa2f-11ea-960d-f2f2604e9d70.png)

# Systemd
![image](https://user-images.githubusercontent.com/37155987/84150533-fba06880-aa2f-11ea-8181-095630c1577a.png)
```bash
sudo systemctl enable goweb
```

# nginx
```bash
sudo apt-get install nginx
sudo nano /etc/nginx/sites-available/covid-gym.com
sudo ln -s /etc/nginx/sites-available/covid-gym.com /etc/nginx/sites-enabled/covid-gym.com
sudo nginx -s reload

```
![image](https://user-images.githubusercontent.com/37155987/84151475-71590400-aa31-11ea-9dbd-6a36b757c01e.png)

<pre>
ubuntu@ip-172-31-49-249:~$ cat /etc/nginx/sites-available/covid-gym.com 
server {
    server_name go.covid-gym.com;

    location / {
        proxy_pass http://localhost:9990;
    }
}

</pre>

# TLS
```bash
sudo add-apt-repository ppa:certbot/certbot -y
sudo apt install python-certbot-nginx
nano /etc/nginx/sites-available/covid-gym.com 
sudo nano /etc/nginx/sites-available/covid-gym.com 
sudo nginx -s reload
sudo certbot --nginx -d covid-gym.com -d www.covid-gym.com
```
<pre>
server {
    server_name covid-gym.com www.covid-gym.com;

    location / {
        proxy_pass http://localhost:9990;
    }


    listen 443 ssl; # managed by Certbot
    ssl_certificate /etc/letsencrypt/live/covid-gym.com/fullchain.pem; # managed by Certbot
    ssl_certificate_key /etc/letsencrypt/live/covid-gym.com/privkey.pem; # managed by Certbot
    include /etc/letsencrypt/options-ssl-nginx.conf; # managed by Certbot
    ssl_dhparam /etc/letsencrypt/ssl-dhparams.pem; # managed by Certbot


}
server {
    if ($host = www.covid-gym.com) {
        return 301 https://$host$request_uri;
    } # managed by Certbot


    if ($host = covid-gym.com) {
        return 301 https://$host$request_uri;
    } # managed by Certbot


    server_name covid-gym.com www.covid-gym.com;
    listen 80;
    return 404; # managed by Certbot
}
</pre>

![image](https://user-images.githubusercontent.com/37155987/84153472-eaf1f180-aa33-11ea-9df8-4c43d55d9d23.png)
