You can download VirtualBox Image with ubuntu server & gitlab deployed

Download here : http://115.com/file/e7h0joq0

Visit this site to get a account, and sign in:

http://www.bugmenot.com/view/115.com

Click the white button to download:

![download](http://i.minus.com/iDKwZrERK3SyQ.png)

Access virtual machine with vagrant:

```bash
$ vagrant box add gitlab /path/to/the/GITLAB-UBUNTU-SERVER-10.04-I386.box
$ vagrant init gitlab
$ vagrant up
```

Vagrant file:

```ruby
Vagrant::Config.run do |config|
  config.vm.box = "gitlab"
  config.vm.network :hostonly, "33.33.33.10"
end
```

Login the machine:

```bash
$ vagrant ssh
```

Restart and upgrade Gitlab Web Server:

```bash
./restart_and_upgarde_gitlabhq
```

Visit the gitlab homepage:

```
http://33.33.33.10
```

GitLab Admin Login:

```bash
user: admin@local.host
pass: 5iveL!fe
```

Enjoy it.