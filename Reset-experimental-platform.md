**Please note:** This will delete all apps and their corresponding data.

SSH into your box:

```shell
ssh platform@your-machine.local # default password is 'geheim'
```

Then delete some directories and reboot:

```
sudo rm -rf /etc/protonet
sudo rm -rf /data
sudo reboot
```