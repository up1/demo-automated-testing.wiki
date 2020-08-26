Welcome to the demo-automated-testing wiki!

Reverse proxy with NGINX
```
worker_processes 2;

events { worker_connections 1024; }

http {
    # upstream api {
    #     server backend:8080;
    # }


    sendfile on;

    server {

        listen 80;

        error_page 404 = @notfound;
        location @notfound {
            return 301 /;
        }

        location / {
           root   /usr/share/nginx/html;
           index  index.html index.htm;
        }

        location /api/ {
            proxy_pass http://backend:8080;
            proxy_set_header  X-Real-IP  $remote_addr;
        }
    }
}
```
