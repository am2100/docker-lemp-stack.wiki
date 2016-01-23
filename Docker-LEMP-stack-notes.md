## The Nginx container

Create a super basic configuration file and save it in the project root directory
```yaml
nginx:
    image: nginx:latest
    ports:
        - 80:80
```

Spin up the container
```
docker-compose up -d
```

Discover the IP address of the running container
```
docker inspect \
  --format='{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}' \
  <container-id>
```

If you see the Nginx welcome screen in your browser at the returned IP Address, then you have a working Nginx container.