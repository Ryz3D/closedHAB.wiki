## Running on the host system

If you want to simply run closedHAB, you can simply clone this repository, install all neccessary packages using ``npm i`` and start it using ``npm start``.

## Running in a Docker Container

I highly suggest using [Docker](https://www.docker.com/) though, as it creates a safe environment in which closedHAB can run (or crash) and you can keep your main filesystem nicely organised. All you need is your setup data and the **docker-compose.yml**, which looks like this:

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

Now you should be able to start writing your [[setup*.yml]] files.

However, for some more information on the Docker setup, see below.

## Notes and settings for running on Docker