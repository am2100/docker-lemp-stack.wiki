## The Nginx container

Create a super basic configuration file and save it in the project root directory
```yaml
nginx:
    image: nginx:latest
    ports:
        - 80:80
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

Look up the IP Address in your browser and with luck you will see a working Nginx container.