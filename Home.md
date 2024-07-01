Welcome to the kitodo-production wiki!

## Test installation

```
podman run --name kitodo -it docker.io/debian:bullseye-slim bash
```

```
cd
apt update
apt install git maven openjdk-11-jdk-headless tomcat9
apt install gnupg imagemagick mysql-server sudo wget
git clone https://github.com/kitodo/kitodo-production.git

export LANG=C.UTF-8
mvn clean install -B '-Pall-tests,flyway,checkstyle,!development'
```