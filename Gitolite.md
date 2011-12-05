### Update gitlab to gitolite 

1. Backup repositories lib
2. Setup gitolite with repository umask 0007
3. Restore repositories lib 
  * Run `chmod -R 770  repositories/` for imported repositories
  * Run `chown -R git:git repositories/` for imported repositories
4. Edit `gitlab.yml` with right config
5. run `bundle exec rake gitolite_rebuild RAILS_ENV=production`