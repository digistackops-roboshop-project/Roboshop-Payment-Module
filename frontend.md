When you open our Website ==> when you click on "PAY NOW" ===>  it will do payment  by connecting with PAYMENT Micro service 

So HERE in Frontend we need to Redirect our Traffic from "Frontend" to "PAYMENT" Micro service 


Update Nginx Reverse Proxy Configuration.
```
vim /etc/nginx/nginx.conf
```
Add the following content

```
user nginx;
worker_processes auto;
error_log /var/log/nginx/error.log notice;
pid /run/nginx.pid;

include /usr/share/nginx/modules/*.conf;

events {
    worker_connections 1024;
}

http {
    log_format  main  '$remote_addr - $remote_user [$time_local] "$request" '
                      '$status $body_bytes_sent "$http_referer" '
                      '"$http_user_agent" "$http_x_forwarded_for"';

    access_log  /var/log/nginx/access.log  main;

    sendfile            on;
    tcp_nopush          on;
    keepalive_timeout   65;
    types_hash_max_size 4096;

    include             /etc/nginx/mime.types;
    default_type        application/octet-stream;

    include /etc/nginx/conf.d/*.conf;

    server {
        listen       80;
        listen       [::]:80;
        server_name  _;
        root         /usr/share/nginx/html;

        include /etc/nginx/default.d/*.conf;

        error_page 404 /404.html;
        location = /404.html {
        }

        error_page 500 502 503 504 /50x.html;
        location = /50x.html {
        }

        location /images/ {
          expires 5s;
          root   /usr/share/nginx/html;
          try_files $uri /images/placeholder.jpg;
        }
        location /api/catalogue/ { proxy_pass http://localhost:8080/; }
        location /api/user/ { proxy_pass http://localhost:8080/; }
        location /api/cart/ { proxy_pass http://localhost:8080/; }
        location /api/shipping/ { proxy_pass http://localhost:8080/; }
        location /api/payment/ { proxy_pass http://localhost:8080/; }
        location /health {
          stub_status on;
          access_log off;
        }

    }
}
```

Restart Your Nginx
```
sudo systemctl restart nginx
```
# Test our Application Showing Product List or Not

When you Click on "PAY NOW" in Frontend ===> The Traffic will redirect to PAYMENT using Above Configuration 		
				
PAYMEN will done and generate the ORDER-ID under that USER 

<img width="822" height="335" alt="image" src="https://github.com/user-attachments/assets/a6303b6b-c8b4-478d-8703-8bcaa12cd141" />


