## How to Setup SwapRusher AMS Server automatic Script

```

#!/bin/bash

uid=$(id -u)
if (($uid != 0)); then
   echo 'Run under root!'
   exit
fi;

if [ -f /etc/redhat-release ]; then
   yum -y update
   yum -y install nginx curl gcc-c++ make wget 
fi

if [ -f /etc/lsb-release ]; then
   apt-get -y update
   apt -y install nginx curl wget
fi

curl -sL https://rpm.nodesource.com/setup_16.x | sudo -E bash - 
mkdir amsserver
cd amsserver
wget https://swaprusher.com/Github/example_of_amsserver_auto.zip
unzip example_of_amsserver.zip
npm install

echo "Enter please your AMS Domain" 
read -p 'AMS Domain: ' domainvar

echo "Enter Bitcoin RPC Server Credentials"

read -p 'Username: ' uservar
read -sp 'Password: ' passvar
read -p 'RPC Port: ' portvar

sed -i "s/user12345/$uservar/" rpc_methods.js
sed -i "s/pass12345/$passvar/" rpc_methods.js
sed -i "s/24359/$passvar/" rpc_methods.js

mkdir -p /etc/nginx/ssl/client

openssl req -nodes -newkey rsa:4096 -keyout /etc/nginx/ssl/client/client_ca_server.key -out client_ca_server.csr -subj "/C=DE/ST=NRW/L=Berlin/O=My Inc/OU=DevOps/CN=$domainvar/emailAddress=dev@ssltun.xyz"

openssl req -new -x509 -days 3650 -key /etc/nginx/ssl/client/client_ca_server.key -out /etc/nginx/ssl/client/client_ca_server.crt -subj "/C=DE/ST=NRW/L=Berlin/O=My Inc/OU=DevOps/CN=$domainvar/emailAddress=admin@$domainvar"

openssl genrsa -out /etc/nginx/ssl/client/user.key 4096
openssl req -new -key /etc/nginx/ssl/client/user.key -out /etc/nginx/ssl/client/user.csr -subj "/C=DE/ST=NRW/L=Berlin/O=My Inc/OU=DevOps/CN=ams_main/emailAddress=admin@swaprusher.com"

openssl x509 -req -days 3650 -in /etc/nginx/ssl/client/user.csr -CA /etc/nginx/ssl/client/client_ca_server.crt -CAkey /etc/nginx/ssl/client/client_ca_server.key -set_serial 01 -out /etc/nginx/ssl/client/user.crt

echo "Autentification Data:"

read -p "Press [Enter] key to see user key"
cat /etc/nginx/ssl/client/user.key

read -p "Press [Enter] key to see user certificate"
cat /etc/nginx/ssl/client/user.crt

read -p "Press [Enter] key to see nginx config example "

echo "server {"
echo "  listen 443 ssl;"
echo "  server_name $domainvar;"
echo "  ssl_certificate /etc/nginx/ssl/ca.pem;"
echo "  ssl_certificate_key /etc/nginx/ssl/private.pem;"
echo "  ssl_protocols TLSv1.2 TLSv1.3;"
echo "  ssl_ciphers 'ECDHE-RSA-AES128-GCM-SHA256:ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-RSA-AES256-GCM-SHA384:ECDHE-ECDSA-AES256-GCM-SHA384:DHE-RSA-AES128-GCM-SHA256:DHE-DSS-AES128-GCM-SHA256:kEDH+AESGCM:ECDHE-RSA-AES128-SHA256:ECDHE-ECDSA-AES128-SHA256:ECDHE-RSA-AES128-SHA:ECDHE-ECDSA-AES128-SHA:ECDHE-RSA-AES256-SHA384:ECDHE-ECDSA-AES256-SHA384:ECDHE-RSA-AES256-SHA:ECDHE-ECDSA-AES256-SHA:DHE-RSA-AES128-SHA256:DHE-RSA-AES128-SHA:DHE-DSS-AES128-SHA256:DHE-RSA-AES256-SHA256:DHE-DSS-AES256-SHA:DHE-RSA-AES256-SHA:!aNULL:!eNULL:!EXPORT:!DES:!RC4:!3DES:!MD5:!PSK';"
echo "  ssl_prefer_server_ciphers on;"
echo "  ssl_client_certificate /etc/nginx/ssl/client/client_ca_server.crt;"
echo "  ssl_verify_depth 2;"
echo "  ssl_verify_client optional;"
echo "    if (\$ssl_client_verify != SUCCESS) {"
echo "      return 404;"
echo "    }"
echo "  location / {"
echo "      proxy_set_header X-Forwarded-Host \$server_name;"
echo "      proxy_set_header X-Forwarded-Port 443;"
echo "      proxy_set_header X-Forwarded-Ssl on;"
echo "      proxy_pass http://localhost:3000;"
echo "    }"
echo "}"

```