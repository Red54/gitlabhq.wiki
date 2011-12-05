### Update gitlab to gitolite 

1. Setup gitolite with repository umask 0007
2. Edit `gitlab.yml` with right config
3. run `rake gitolite_rebuild RAILS_ENV=production`