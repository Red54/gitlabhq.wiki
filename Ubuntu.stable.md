## Ubuntu installation

### Preparing

* install git
* generate ssh key

### 1. Clone gitlab easy install repo 

```bash
  git clone git://github.com/gitlabhq/gitlabhq_install.git

  cd gitlabhq_install`
```

### 2. Install packages required for ruby 1.9.2

```bash
./ubuntu_packages.sh
```

### 3. Install ruby 1.9.2

```bash
./ubuntu_ruby.sh
```

### 4. Install gitolite with umask 0007(required)  

```bash
./ubuntu_gitolite.sh
```

### 5. logout & login again

### 6. Clone & setup gitlab, install required packages & gems

```bash
./ubuntu_gitlab.sh
```

### 7. Start server

`bundle exec rails s -e production`

### 8. Visit [http://localhost:3000](http://localhost:3000)

### 9. Login with credentials:

User - `admin@localhost.com`

Password - `5iveL!fe`
