### Update gitlab to gitolite 

1. Backup repositories lib
2. Setup gitolite with repository umask 0007
3. Restore repositories lib 
3.1 Run `chmod -R 770  repositories/` for imported repositories
3.2 Run `chown -R git:git repositories/` for imported repositories
4. Edit `gitlab.yml` with right config
5. run `bundle exec rake gitolite_rebuild RAILS_ENV=production`