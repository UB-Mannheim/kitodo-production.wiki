Welcome to the kitodo-production wiki!

## Test installation

```
podman run --name kitodo -it docker.io/debian:bullseye-slim bash
```

```
cd
apt install git openjdk-11-jdk-headless tomcat9
git clone https://github.com/kitodo/kitodo-production.git
```