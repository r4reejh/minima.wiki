## Install Node
```
curl -sL https://deb.nodesource.com/setup_10.x -o nodesource_setup.sh
sudo bash nodesource_setup.sh
sudo apt install nodejs
```
## Install pm2
```
sudo npm i -g pm2
```

## Install Nginx
```
sudo apt install nginx
```

## Generate nginx config on nginxconfig.io (generate for http only)
```
echo <base64_string> | base64 --decode > http-config.zip
mkdir http-config && unzip http-config http-config/
cp /etc/nginx/mime.types ./http-config/
rm -rf /etc/nginx/*
cp ./http-config/* -r /etc/nginx/

sudo nginx -t
sudo service nginx restart
```
## Generate letsencrypt certificate
```
sudo wget https://dl.eff.org/certbot-auto -O /usr/sbin/certbot-auto
sudo chmod a+x /usr/sbin/certbot-auto
sudo certbot-auto --nginx -d example.com -d www.example.com
```

## Auto generate letsencrypt certificate
Add to crontab:
```
0 2 * * * sudo /usr/sbin/certbot-auto -q renew
```