# deploy
## setting
```
$ git remote add heroku https://git.heroku.com/task-driver.git
$ git remote -v
```
## before deploying
```
$ docker-compose run web rails assets:precompile RAILS_ENV=production
```
## deploy to heroku
```
$ git push heroku
```

## after deploying
### if you have changed database's table structure
```
$ heroku run rails db:migrate #migration after changed database setting
```