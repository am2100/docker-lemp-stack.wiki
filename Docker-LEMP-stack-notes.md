* [The Nginx container](#wiki-the-nginx-container)
* [The PHP container](#wiki-the-php-container)
* [The App container](#wiki-the-app-container)
* [Preparing the PHP container for linking to MySQL](#wiki-preparing-the-php-container-for-linking-to-mysql)
* [The MySQL and MySQL data containers](#wiki-the-mysql-and-data-containers)
 * [The MySQL container](#wiki-the-mysql-container)
 * [The MySQL Data container](#wiki-the-mysql-data-container)
 * [Testing the database connection](#wiki-testing-the-connection-to-the-database)
 * [Accessing the running MySQL container](#wiki-accessing-the-running-mysql-container)
 * [Adding a new table](#wiki-adding-a-new-table)
 * [Managing the MySQL Data container](#wiki-managing-the-mysql-data-container)
   * [Removing dangling volumes](#wiki-removing-dangling-volumes)
* [The phpMyAdmin container](#wiki-the-phpmyadmin-container)
* [Useful docker-compose commands](#wiki-useful-docker-compose-commands)

---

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

[Back to top](#)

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

Now when you run `docker-compose up -d`, Docker will detect the configuration changes, pull the php image and start the containers again.

Browsing the nginx container's IP address again will now display the conent of `index.php` in the browser.

Because we are making use of `volumes` in our `docker-compose.yml` configuration, the current directory is in sync with the containers'. Open `index.php` and change the page title to "Hello Universe!". Save and reload the page. The change appears in the browser.

Now we have got two containers for Nginx and PHP, talking to each other and serving files we can update from our host machine and see the result instantly.

[Back to top](#)

## The App container

At this point, both of our containers have the same host directory mounted inside themselves. It is common docker practice however to refactor access to this data using an additional container called a `data container`.

Change the contents of `docker-compose.yml`:
```yaml
nginx:
    build: ./nginx/
    ports:
        - 80:80
    links:
        - php
    volumes_from:
        - app

php:
    image: php:7.0-fpm
    expose:
        - 9000
    volumes_from:
        - app

app:
    image: php:7.0-fpm
    volumes:
        - .:/var/www/html
    command: "true"
```

The `app` container has only one purpose which is to hold the application code.

Because the container doesn't actively do anything, it doesn't need to run, it simply needs to exist. `docker-compose` will create the container, run the command `true` and then stop the container. The container will still be accessible to other containers, but no extra system resources will be required to make it available to them.

The `app` container is created from the `php` image. Not because any `php` functionality is required by it, but because this image already exists and re-using it doesn't take up any extra drive space. Using a 'data-only' image such as `busybox` is often recommended in docker tutorials, but this approach unnecessarily uses up valuable system resources.

The last change that was made to the `docker-compose.yml` file was to change the `volumes` keys in the `nginx` and `php` containers to the `volumes_from` key. This tells Docker Compose to mount the `volumes` from `app` into each container.

Check everything is still working
```bash
docker-compose up -d
```

Because the `app` container is not running, it will not be listed by the `docker ps` command. Use
```bash
docker ps -a
```
to see all your containers including those that are in a stopped state.

[Back to top](#)

## Preparing the PHP container for linking to MySQL
We'll store build instructions for our `php` container in a `php/` directory.

```bash
mkdir php
touch Dockerfile 
```

Add the following content to the `Dockerfile`:
```bash
FROM php:7.0-fpm

RUN docker-php-ext-install pdo_mysql
```
Instructions on how to install php extensions on the image are available from the [php image docs](https://hub.docker.com/_/php/). We are installing the `pdo_mysql` extension so that we can connect to the database.

Update `docker-compose.yml` so that it will build the `php` image from the newly added `Dockerfile`. Additionally add a link from the `php` container to the `mysql` container that will be built next.
```yaml
php:
    build: ./php/
    expose:
        - 9000
    links:
        - mysql
    volumes_from:
        - app
```

At this point your project structure should look like this:
```
root-directory
  |- nginx
  |    |- default.conf
  |    `- Dockerfile
  |- php
  |    `- Dockerfile
  |- docker-compose.yml
  `- index.php
```

[Back to top](#)

## The MySQL and data containers

Update `docker-compose.yml` to include:
```yaml
mysql:
    image: mysql:latest
    volumes_from:
        - data
    environment:
        MYSQL_ROOT_PASSWORD: secret
        MYSQL_DATABASE: project
        MYSQL_USER: project
        MYSQL_PASSWORD: project

data:
    image: mysql:latest
    volumes:
        - /var/lib/mysql
    command: "true"
```
[Back to top](#)

### The MySQL container
Our `mysql` container is built from the [official MySQL image](https://hub.docker.com/_/mysql/).

We can inject custom configuration information into our container using the `environment` key. All the available environment variables that can be supplied to the MySQL container are listed in the [MySQL image docs](https://hub.docker.com/_/mysql/). We are only setting the essential ones in this case.

[Back to top](#)

### The MySQL Data container
The only purpose of the `data` container is to hold the data contained in `/var/lib/mysql` on the container.

To save disk space we re-use the `mysql` image and the `command: "true"` key/value pair will stop the container immediately after it has been created.

In this case however, we are not declaring a specific host directory to mount into the container at `/var/lib/mysql`.  We don't need to know where this directory is on the host machine so we just let Docker Compose take care of the details.

*N.b.* if this volume already contains MySQL data, the `MYSQL_ROOT_PASSWORD` variable will be ignored and if the `MYSQL_DATABASE` already exists, it will remain untouched.

[Back to top](#)

### Testing the connection to the database
Update `index.php` to read:

```php
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="utf-8">
    <title>Hello World!</title>
  </head>
  <body>
    <img src="http://blog.osteel.me/images/2015/12/18/docker-tutorial2.gif" alt="Hello World!" />
    <?php
    $database   = $user = $password = "project";
    $host       = "mysql";
    $connection = new PDO("mysql:host={$host};dbname={$database};charset=utf8", $user, $password);
    $query      = $connection->query("SELECT TABLE_NAME FROM information_schema.TABLES WHERE TABLE_TYPE='BASE TABLE'");
    $tables     = $query->fetchAll(PDO::FETCH_COLUMN);

    if (empty($tables)) {
      echo "<p>There are no tables in database \"{$database}\".</p>";
    } else {
      echo "<p>Database \"{$database}\" has the following tables:</p>";
      echo "<ul>";
      foreach ($tables as $table) {
        echo "<li>{$table}</li>";
      }
      echo "</ul>";
    }
    ?>
  </body>
</html>
```
Run `docker-compose up -d` again, and view the updated `index.php` file in your browser using the IP address given for the nginx container (See [The Nginx container](#wiki-the-nginx-container))

[Back to top](#)

### Accessing the running MySQL container

Copy the container ID of the running MySQL container, and run:
```
docker exec -it <container-id> /bin/bash
```

Alternatively you can use the container name:
```
docker exec -it <container-name> /bin/bash
```

You are now running an interactive shell session inside the container. To enter the MySQL CLI run:
```
mysql -uroot -psecret
```

Inside the MySQL CLI run:
```
show databases;
```

[Back to top](#)

### Adding a new table

Create a new table in the `project` database:
```
mysql> use project
mysql> CREATE TABLE users (id int);
```

Refresh `index.php` in the browser and you should now see the `users` table listed.

You can leave the MySQL CLI with `\q`. Exit the container with `CTRL + d`.

[Back to top](#)

### Managing the MySQL Data container

When we set up our data volume and omitted to specify a host directory for our volume, we let Docker Compose mount a directory of its choice from the host machine into `/var/lib/mysql`.

```yaml
data:
    image: mysql:latest
    volumes:
        - /var/lib/mysql
    command: "true"
```

To find out where the data volume is mounted on the host machine, run:
```bash
docker inspect --format "{{ range .Mounts }}{{ .Source }}{{end}}" <container-id>
> /var/lib/docker/volumes/4317c3da51cabf262cb7b641df606169d361611022a794369a93e7345555616b/_data
```

[Back to top](#)

#### Removing dangling volumes

Removing a container without explicitly removing it's volume results in a dangling volume - an orphaned volume that sticks around taking up disk space.

To avoid dangling volumes, use the `-v` option when you remove your container:

```
docker rm -v <container-id>
```

If you have removed a container without using the `-v` option, you can get rid of any dangling volumes with:
```
docker volume rm $(docker volume ls -qf dangling=true)
```

The `-q` option returns only volume names, and the `-f` option filters the results to return only volumes where `dangling=true`.

[Back to top](#)

## The phpMyAdmin container

Add the following lines to the `docker-compose.yml` file:
```yaml
phpmyadmin:
    image: phpmyadmin/phpmyadmin:4.5.3.1-1
    ports:
        - 8080:8080
    links:
        - mysql
    environment:
        PMA_HOST: mysql
```
This container uses the official [phpMyAdmin](https://hub.docker.com/r/phpmyadmin/phpmyadmin/) image, 4.5.3.1-1 tag. The service is made available to the host on port `8080`. The phpMyAdmin container is linked to the MySQL container. Finally the address/host name of the MySQL server is set to the mysql container with the `PMA_HOST` environment variable.

PhpMyAdmin is now accessible in the browser using the phpmyadmin container IP address on port `:8080`.

[Back to top](#)

## Useful docker-compose commands

Show all containers listed in the `docker-compose.yml` file whether running or not:
```
docker-compose ps
```

Stop all containers listed in the `docker-compose.yml` file:
```
docker-compose stop
```

Remove all stopped containers listed in the `docker-compose.yml` file:
```
docker-compose rm
```

To remove any dangling volumes at the same time, use the `-v` option:
```
docker-compose rm -v
```

Display log messages for all containers listed in the `docker-compose.yml` file:
```
docker-compose logs
```