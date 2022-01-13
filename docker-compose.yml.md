## Running on the host system

If you want to just run closedHAB, you can simply clone this repository, install all neccessary packages using ``npm i``, create your ``setup/addon_setup`` folder and [[setup*.yaml]] and start using ``npm start``.

## Running in a Docker Container

I highly suggest using [Docker](https://www.docker.com/) though, as it creates a safe environment in which closedHAB can run (or crash) and you can keep your main filesystem nicely organised. All you need is your setup folder and the _docker-compose.yml_, which looks like this:

```yml
version: "2.2"
services:
  closedhab:
    container_name: "closedhab"
    image: "mircoheitmann/closedhab:latest"
    restart: always
    network_mode: host
    volumes:
      - "./setup:/usr/src/closedhab/setup"
```

This is enough information to pull the [Docker Image](https://hub.docker.com/r/mircoheitmann/closedhab) and start it, all you need to do is run

```
docker-compose up -d
```

Now you should be able to start writing your [[setup*.yaml]] files.

However, for some more information on the Docker setup, see below.

## Notes and settings for running on Docker

### image

If you want the very newest version, change

```yml
image: "mircoheitmann/closedhab:latest"
```

to

```yml
image: "mircoheitmann/closedhab:nightly"
```

### restart

If you don't want to start the container manually, remove

```yml
restart: always
```

### network_mode

If you don't use the Homekit addon, I'd recommend to remove

```yml
network_mode: host
```

and instead use

```yml
ports:
  - "8087:8087"
```

But you will need to manually choose which ports closedHAB needs. 8087 is the default port for the close web app and REST API.

I have not been able to get Homekit to run with manually set ports, but it would be nicer for the architecture of the container.

### volumes

If you want to change where the setup folder is located, edit the left side of the volume mount:

```yml
volumes:
  - "./setup:/usr/src/closedhab/setup"
```