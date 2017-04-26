**Puma:** Simple & Fast http webserver for Ruby / Rails application

**Nginx:** Nginx is an open source HTTP Web server and reverse proxy server. Nginx can also operate as an IMAP/POP3 mail proxy server as well as function as a load balancer and HTTP cache server.

-> We need to make Puma & Nginx work together.

**Idea:**
* start Rails app by Puma via port A, on unix socket XXXX
* Tell NGinx listen port B, but on the same unix socket XXXX
-> When we access port B, Nginx will show what its have from unix socket XXXX 

**STEP**
* Step 1: configure `puma.rb`
```
threads_count = ENV.fetch("RAILS_MAX_THREADS") { 2 }.to_i
threads threads_count, threads_count
bind "unix:/home/colin/projects/lms/tmp/lms.sock"
environment ENV.fetch("RAILS_ENV") { "development" }
#daemonize true
pidfile '/home/colin/projects/lms/tmp/pids/puma.pid'

port        ENV.fetch("PORT") { 3001 }

```

* step 2: install nginx

```
$ sudo apt-get install nginx
```

* step 3: Configure `nginx.conf` 
 * 3.1 * to use your user
 `sudo gedit /etc/nginx/nginx.conf`
```
user colin;
worker_processes auto;
pid /run/nginx.pid;

events {
	worker_connections 768;
	# multi_accept on;
}

http {

	##
	# Basic Settings
	##

	sendfile on;
	tcp_nopush on;
	tcp_nodelay on;
	keepalive_timeout 65;
	types_hash_max_size 2048;
	# server_tokens off;

	# server_names_hash_bucket_size 64;
	# server_name_in_redirect off;

	include /etc/nginx/mime.types;
	default_type application/octet-stream;

	##
	# SSL Settings
	##

	ssl_protocols TLSv1 TLSv1.1 TLSv1.2; # Dropping SSLv3, ref: POODLE
	ssl_prefer_server_ciphers on;

	##
	# Logging Settings
	##

	access_log /var/log/nginx/access.log;
	error_log /var/log/nginx/error.log;

	##
	# Gzip Settings
	##

	gzip on;
	gzip_disable "msie6";

	# Virtual Host Configs
	##

	include /etc/nginx/conf.d/*.conf;
	include /etc/nginx/sites-enabled/*;
}


```

* 3.2: Configure nginx to listen on the same socket with puma 
 `sudo gedit /etc/nginx/sites-enabled/default`

```
upstream my_app {
  server unix:/home/colin/projects/lms/tmp/lms.sock;
}

server {
  listen localhost:3000;
  #server_name myapp.spannersoftware.com;

  access_log /home/colin/projects/lms/log/access.log;
  error_log /home/colin/projects/lms/log/error.log;
  root /home/colin/projects/lms/public;

  location / {
    try_files /maint.html $uri @ruby;
  }

  location @ruby {
    proxy_pass http://my_app;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header Host $http_host;
    proxy_redirect off;
  }

  location /cable {
     proxy_pass http://my_app;
     proxy_http_version 1.1;
     proxy_set_header Upgrade $http_upgrade;
     proxy_set_header Connection "upgrade";
  }
}
```
 * 3.3 remove redundant files caused by gedit

```
sudo rm /etc/nginx/nginx.conf~
sudo rm /etc/nginx/sites-enabled/default~
```

* step 4: Run Puma
```
$ puma -C config/puma.rb -e development
```

* step 5: run nginx

```
$ sudo service nginx start
```

* Bonus

  * stop nginx `sudo service nginx stop`
  * stop puma

```
ps aux | grep puma
sudo kill -9 port_number_1 port_number_2

```

