You can download vmware image with ubuntu server & gitlab deployed

VirtualBox also support

Access to virtual machine:

user: notroot

pass: gitlabhq

[ubuntu server 10.04 (501 MB)](http://downloads.gitlabhq.com/gitlab-ubuntu-server-10.04-amd64.zip)

Important! After login - rebuild ssh keys

```
ssh-keygen -t rsa

sudo -H -u git gitosis-init < ~/.ssh/id_rsa.pub

```

Admin login details for webUI

user: admin@local.host

pass: 5iveL!fe