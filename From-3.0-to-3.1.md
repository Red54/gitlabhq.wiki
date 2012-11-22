__IMPORTANT!__ 

In this release we also moved Resque jobs under own gitlab namespace. 
Despite a lot of advantages it requires from our users an attention while updating. 
You need to replace gitolite post-receive hook with new one. 
Most of projects has post-receive file as symlink to gitolite /home/git/.gitolite/hooks/post-receive. 
But some of them may have a real file. In this case you should rewrite it with symlink to gitolite hook. 
I wrote a bash script which will do it automatically for you. Just make sure all path inside is valid for you


### 1. Stop server & resque

    sudo service gitlab stop

### 2. Update GitLab

```bash

# Get latest code
sudo -u gitlab -H git fetch
sudo -u gitlab -H git checkout v3.1.0

# Install new charlock_holmes
sudo gem install charlock_holmes --version '0.6.9'

# Install gems
sudo -u gitlab -H bundle install --without development test postgres

# Migrate db
sudo -u gitlab -H bundle exec rake db:migrate RAILS_ENV=production


```

### 3. Update post-receive hooks

```bash

# Rewrite hook
sudo cp ./lib/hooks/post-receive /home/git/.gitolite/hooks/common/post-receive
sudo chown git:git /home/git/.gitolite/hooks/common/post-receive

```

#### Rewrite hooks in all projects to symlink gitolite hook

```bash
# 1. Check for valid path
sudo -u gitlab -H vim lib/support/rewrite-hooks.sh

# 2. Run script
sudo -u git -H lib/support/rewrite-hooks.sh
```


### 4. Check app status

```bash

# Check APP Status
sudo -u gitlab -H bundle exec rake gitlab:app:status RAILS_ENV=production



```


### 5. Start all 

    sudo service gitlab start