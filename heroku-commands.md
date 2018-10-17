# deploy
## before deploying
```
$ docker-compose web rails assets:precompile RAILS_ENV=production
```
## deploy to heroku
```
$ git remote -v #make sure that you have set heroku remote repository
$ git push heroku
```

## after deploying
### if you have changed database's table structure
```
$ heroku run rails db:migrate #migration after changed database setting
```