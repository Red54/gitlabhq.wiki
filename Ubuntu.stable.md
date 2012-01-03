### Preparing

* install git
* generate ssh key

### 1. Install ruby 1.9.2 (skip if exists)

```bash
sudo apt-get install -y wget curl gcc checkinstall libxml2-dev libxslt-dev sqlite3 libsqlite3-dev libcurl4-openssl-dev libc6-dev libssl-dev libmysql++-dev make build-essential zlib1g-dev libicu-dev redis-server
wget http://ftp.ruby-lang.org/pub/ruby/1.9/ruby-1.9.2-p290.tar.gz
tar xfvz ruby-1.9.2-p290.tar.gz
cd ruby-1.9.2-p290
./configure
make
sudo make install
```

### 2. Create git user & install gitolite

```bash

sudo apt-get install openssh-server 

sudo adduser \
  --system \
  --shell /bin/sh \
  --gecos 'git version control' \
  --group \
  --disabled-password \
  --home /home/git \
  git

# Add your user to git group
sudo usermod -a -G git `eval whoami` 

# copy your pub key to git home
sudo cp ~/.ssh/id_rsa.pub /home/git/rails.pub

# clone gitolite
sudo -u git -H git clone git://github.com/gitlabhq/gitolite /home/git/gitolite

# install gitolite
sudo -u git -H /home/git/gitolite/src/gl-system-install

# Setup (Dont forget to set umask as 0007!!)
sudo -u git -H sh -c "PATH=/home/git/bin:$PATH; gl-setup ~/rails.pub"

sudo chmod -R g+rwX /home/git/repositories/
sudo chown -R git:git /home/git/repositories/

```

!!! Logout & login again to apply git group to your user

### 3. Install packages required fr gitlabhq

```bash
sudo apt-get install python-dev python-pip redis-server libicu-dev
sudo pip install pygments
sudo gem install bundler
```

### 4. Install gitlabhq

```bash
git clone git://github.com/gitlabhq/gitlabhq.git
cd gitlabhq
bundle install --without development test
sudo gem install charlock_holmes
bundle exec rake db:setup RAILS_ENV=production
bundle exec rake db:seed_fu RAILS_ENV=production
```

### 5. Start server

`bundle exec rails s -e production`

### 6. Visit [http://localhost:3000](http://localhost:3000)

### 7. Login with credentials:

User - `admin@localhost.com`

Password - `5iveL!fe`
