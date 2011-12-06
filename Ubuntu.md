## 0. Preparing

* install git
* generate ssh key

## 1. Clone project
```bash
git clone git://github.com/gitlabhq/gitlabhq.git

cd gitlabhq/
```

## 2. Install Ruby 

```bash
# if you dont have ruby installed
sudo ./install/ubuntu_ruby.sh
```


## 3. Install & setup Gitolite
### IMPORTANT!!! Set repository umask as 0007 for gitolite during setup

```bash
sudo ./install/ubuntu_gitolite.sh
```

## 4. Setup Gitlab

```bash
# Gitlab gems install & db setup
sudo ./install/ubuntu_gitlab.sh
```

## 5. Run server

```bash
rails s -e production
```