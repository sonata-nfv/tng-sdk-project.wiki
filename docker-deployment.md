# Docker deployment

Cheat sheet with commands to build and run `tng-sdk-project` in service mode within a Docker container.

**Build and run docker**

```bash
./pipeline/build/build.sh
# start detached
docker run --rm -d -p 5098:5098 --name tng-sdk-project registry.sonata-nfv.eu:5000/tng-sdk-project
# start attached (prefix with winpty on Windows) - then use separate terminal
docker run --rm -it -p 5098:5098 --name tng-sdk-project registry.sonata-nfv.eu:5000/tng-sdk-project
```

Attach to running, detached container:

```bash
docker attach tng-sdk-project
```

**Get the container's IP**

```bash
$ docker-machine ip default
192.168.99.100
```

**Test connection**

```bash
curl http://192.168.99.100:5098/api/v1/pings
```

**Stop container**

```bash
docker stop tng-sdk-project
```