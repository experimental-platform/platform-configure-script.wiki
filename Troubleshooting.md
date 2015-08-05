## Password forgotten

SSH into your box:
```shell
ssh platform@your-machine.local # default password "geheim"
```

Delete password storage file:
```shell
rm /etc/protonet/password
```

Now go to the admin UI of your box, there you will be greeted by the setup wizard where you can set a new password.