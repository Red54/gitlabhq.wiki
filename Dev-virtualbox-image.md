### Coming soon!

### Contain GITLAB setup Jun 30, vim, git. 

### 1. Download VM image & start it

[Ubuntu Server 12.04 x86](http://)

### 2. Use ssh access to dev vm

```
ssh gitlab@192.168.0.100
password: 5iveL!fe
```

### 3. Start server, resque

```
ruby ~/dev.rb
```

Export display for selenium tests

```
export DISPLAY=:99
```

### 4. Setup dev env

1. Edit .gitconfig
2. Regenerate ssh key

```
ssh-keygen -t rsa
sudo -H -u git gitosis-init < ~/.ssh/id_rsa.pub
```

### 5. Access web server

```
Admin login details for webUI
user: admin@local.host
pass: 5iveL!fe
```