You can download vmware image with ubuntu server & gitlab deployed

Access to virtual machine:

user: gitlabhq

pass: gitlabhq

[ubuntu server 10.04 (800 MB)](http://gitlabhq.com/gitlab.torrent)

Important! After login - rebuild ssh keys

```
ssh-keygen -t rsa

sudo -H -u git gitosis-init < ~/.ssh/id_rsa.pub

```

Admin login details for webUI

user: admin@local.host

pass: 5iveL!fe