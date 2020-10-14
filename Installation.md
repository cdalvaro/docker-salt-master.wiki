# Installation

Automated builds of the image are available on [Dockerhub](https://hub.docker.com/r/cdalvaro/docker-salt-master/) and is the recommended method of installation.

```sh
docker pull cdalvaro/docker-salt-master:latest
```


These images are also available from [Quay.io](https://quay.io/repository/cdalvaro/docker-salt-master):

```sh
docker pull quay.io/cdalvaro/docker-salt-master:latest
```

and from [GitHub Container Registry](https://github.com/users/cdalvaro/packages/container/package/docker-salt-master):

```sh
docker pull ghcr.io/cdalvaro/docker-salt-master:latest
```

Alternatively, you can build the image locally.

```sh
docker build -t cdalvaro/docker-salt-master github.com/cdalvaro/docker-salt-master
```