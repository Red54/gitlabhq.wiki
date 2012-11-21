### 1. Stop server & resque

    sudo service gitlab stop

### 2. Follow instructions

```bash

# Get latest code
git pull origin stable

# Install new charlock_holmes
sudo gem install charlock_holmes --version '0.6.9'

# Install gems
bundle install --without development test postgres

# Migrate db
bundle exec rake db:migrate RAILS_ENV=production

# Rewrite hook
sudo cp ./lib/hooks/post-receive /home/git/.gitolite/hooks/common/post-receive
sudo chown git:git /home/git/.gitolite/hooks/common/post-receive

# make symlink to gitolite hook in every repo like 
sudo -u git -H ln -s -f /home/git/.gitolite/hooks/common/post-receive /home/git/repositories/projectname.git/hooks/post-receive

# Check APP Status
bundle exec rake gitlab:app:status RAILS_ENV=production

```


### 3. Start all 

    sudo service gitlab start
