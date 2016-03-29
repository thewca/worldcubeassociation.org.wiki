(Relevant issue: https://github.com/cubing/worldcubeassociation.org/issues/307)

How to run migrations on production or staging after deploying the latest code:

`~/worldcubeassociation.org @production> RAILS_ENV=production bin/rake db:migrate`

Vagrant stuff
```
vagrant ssh noregs
screen -r
^a "
RACK_ENV=development DATABASE_URL=mysql2://root:pentagon-pouncing-flared-trusted@localhost/cubing bundle exec rspec
RACK_ENV=development DATABASE_URL=mysql2://root:pentagon-pouncing-flared-trusted@localhost/cubing bundle exec rake db:reset
RACK_ENV=development DATABASE_URL=mysql2://root:pentagon-pouncing-flared-trusted@localhost/cubing bundle exec rake db:migrate
RACK_ENV=development DATABASE_URL=mysql2://root:pentagon-pouncing-flared-trusted@localhost/cubing bundle exec rake db:migrate:status
bundle exec rake routes
```

Password for all WCA accounts is "wca"