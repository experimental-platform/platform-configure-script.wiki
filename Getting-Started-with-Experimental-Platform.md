This page assumes that you successfully deployed your first "hello world" app.

## Persist data

Files that were written by your app will be deleted after your next push unless they are stored in ``/data``.

### Examples

* [Dockerfile with MySQL](tbd)
* [MySQL, Apache and PHP](https://github.com/experimental-platform/docker-mysql-apache-php-example)
* [Storing JSON files via node.js](https://github.com/experimental-platform/toilet-status/blob/master/index.js)

## SSH into your app

SSH into your box:

```shell
ssh platform@your-machine.local # default password is 'geheim'
```

Copy the container id of your app

```shell
docker ps
```

Enter the docker container

```shell
docker exec -it <container-id> bash
```

## Logs

SSH into your box:

```shell
ssh platform@your-machine.local # default password is 'geheim'
```

Copy the container id of your app

```shell
docker ps
```

Tail -f your app's logs

```shell
docker logs -f <container-id>
```

## Update your machine

Either use the button in the frontend under "Configuration" or ssh into the box and execute:

```shell
sudo /opt/bin/platform-configure
```