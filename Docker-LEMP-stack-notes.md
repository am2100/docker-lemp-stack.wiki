## The Nginx container

Create a super basic configuration file and save it in the project root directory
```yaml
nginx:
    image: nginx:latest
    ports:       # Connect port 80 on the container
        - 80:80  # to port 80 on the host.
```

Spin up the container
```bash
docker-compose up -d
```

Discover the IP address of the running container
```bash
docker inspect \
  --format='{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}' \
  <container-id>
```

Look up the IP Address in your browser and you should see a working Nginx service.

## The PHP container

Instead of simply using a base image for our nginx service, we'd like to control how it's built, and provide some default server configuration information into the mix. We can store the `Dockerfile` and `default.conf` file we'll need in an `nginx/` directory.

```bash
mkdir nginx
```

First, update the docker-compose.yml file
```yaml
nginx:                     # Specify the location of the Dockerfile from
    build: ./nginx/        # which the nginx container will be built.
    ports:
        - 80:80
    links:                 # Tell docker-compose that it needs to link 
        - php              # the nginx container to the php container.
    volumes:               # Give the nginx container access to 
        - .:/var/www/html  # the content it needs to serve.

php:
    image: php:7.0-fpm     # Use the official PHP image:tag.
    expose:                # Use the expose key to make port 9000 only available
        - 9000             # to other containers, and not the host machine.
    volumes:               # Mount the current directory inside the container
        - .:/var/www/html  # in the /var/www/html directory.
```
Specifying a `volume` means that the content of the current directory on the host machine will be in sync with the container's. This content will be persistent even if we destroy the container.

Create the following `Dockerfile` and put it in the `nginx` directory.
```
FROM nginx:latest                                   # Start with the default
                                                    # Nginx image we used earlier.
COPY ./default.conf /etc/nginx/conf.d/default.conf  # Replace the default configuration
                                                    # with our own.
```

Create the following `default.conf` file and put it in the `nginx/` directory.
```bash
server {
    listen 80 default_server;
    root /var/www/html;
    index index.html index.php;

    charset utf-8;

    location / {
        try_files $uri $uri/ /index.php?$query_string;
    }

    location = /favicon.ico { access_log off; log_not_found off; }
    location = /robots.txt  { access_log off; log_not_found off; }

    access_log off;
    error_log  /var/log/nginx/error.log error;

    sendfile off;

    client_max_body_size 100m;

    location ~ \.php$ {
        fastcgi_split_path_info ^(.+\.php)(/.+)$;
        fastcgi_pass php:9000;
        fastcgi_index index.php;
        include fastcgi_params;
        fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
        fastcgi_intercept_errors off;
        fastcgi_buffer_size 16k;
        fastcgi_buffers 4 16k;
    }

    location ~ /\.ht {
        deny all;
    }
}
```
The significant line is:
```bash
fastcgi_pass php:9000
```

This tells Nginx to proxy all requests to port 9000 of the php container: that's what the `links` key from the config for the nginx container in the `docker-compose.yml` file was for.

Verify that `.php` files are being properly interpreted. Add the following `index.php` file to the root directory.
```php
<!DOCTYPE html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        <title>Hello World!</title>
    </head>
    <body>
        <img src="http://blog.osteel.me/images/2015/12/18/docker-tutorial2.gif" alt="Hello World!" />
    </body>
</html>
```

At this point your project structure should look like this:
```
root-directory
  |- nginx
  |    |- default.conf
  |    `- Dockerfile
  |- docker-compose.yml
  `- index.php
```