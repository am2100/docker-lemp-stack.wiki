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
Create a new directory to hold the `Dockerfile` we will use to build a more sophisticated `nginx` container
```bash
mkdir nginx
touch nginx/Dockerfile
```
Add build instructions to the Dockerfile
```docker
FROM nginx:latest

COPY ./default.conf /etc/nginx/conf.d/default.conf
```
Update the docker-compose.yml file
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
