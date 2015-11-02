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
