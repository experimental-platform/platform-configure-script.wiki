This page assumes that you successfully deployed your first "hello world" app.

## Persist data

Files that were written by your app will be deleted after your next push unless they are stored in ``/data``.
The [Rails example](https://github.com/experimental-platform/rails-hello-world/blob/master/config/database.yml#L25) already stores the sqlite file there.

### Examples

* [Storing JSON files via node.js](https://github.com/experimental-platform/toilet-status/blob/master/index.js)
* [MySQL, Apache and PHP](https://github.com/experimental-platform/docker-mysql-apache-php-example)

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

```shell
ssh -p 8022 dokku@<your-box>.local logs <your-app-name> -t
```

## Update your machine

Either use the button in the frontend under "Configuration" or ssh into the box and execute:

```shell
sudo /opt/bin/platform-configure
```

## Reset experimental platform

**Please note:** This will delete all apps and their corresponding data.

```
rm -rf /etc/protonet
rm -rf /data
reboot
```