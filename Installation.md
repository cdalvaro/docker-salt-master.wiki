Automated builds of the image are available on
[GitHub Container Registry](https://github.com/cdalvaro/docker-salt-master/pkgs/container/docker-salt-master) and is
the recommended method of installation.

```sh
docker pull ghcr.io/cdalvaro/docker-salt-master:3005_1
```

You can also pull the latest tag which is built from the repository `HEAD`

```sh
docker pull ghcr.io/cdalvaro/docker-salt-master:latest
```

These images are also available
from [Docker Registry](https://hub.docker.com/r/cdalvaro/docker-salt-master):

```sh
docker pull cdalvaro/docker-salt-master:latest
```

and from [Quay.io](https://quay.io/repository/cdalvaro/docker-salt-master):

```sh
docker pull quay.io/cdalvaro/docker-salt-master:latest
```

Alternatively, you can build the image locally using `make` command:

```sh
make release
```