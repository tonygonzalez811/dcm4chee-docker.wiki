```
$ sudo apt-get update
$ sudo apt-get install nginx
```

```
$ sudo sh -c "echo -n 'autana:' >> /etc/nginx/.htpasswd"
```

```
$ sudo sh -c "openssl passwd -apr1 >> /etc/nginx/.htpasswd"
```

```
cat /etc/nginx/.htpasswd
```

```
Output
autana:$apr1$wI1/xXxXxXxXxXxXxXxXxXxXxXx
```

```
$ sudo apt-get update
$ sudo apt-get install apache2-utils
```

```
$ sudo htpasswd -c /etc/nginx/.htpasswd autana
```

```
cat /etc/nginx/.htpasswd
```

```
Output
autana:$apr1$wI1/xXxXxXxXxXxXxXxXxXxXxXx
```

```
$ sudo nano /etc/nginx/sites-available/default
```

```
server {
    listen 80 default_server;
    listen [::]:80 default_server ipv6only=on;

    root /usr/share/nginx/html;
    index index.html index.htm;

    server_name localhost;

    location / {
        try_files $uri $uri/ =404;
    }
}
```
agreguemos:

<span style="color:blue">auth_basic "Restricted Content";</span>

<span style="color:blue">auth_basic_user_file /etc/nginx/.htpasswd;</span>

```
server {
    listen 80 default_server;
    listen [::]:80 default_server ipv6only=on;

    root /usr/share/nginx/html;
    index index.html index.htm;

    server_name localhost;

    location / {
        try_files $uri $uri/ =404;
        auth_basic "Restricted Content";
        auth_basic_user_file /etc/nginx/.htpasswd;
    }
}
```

```
$ sudo service nginx restart
```