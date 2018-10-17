# deploy
## setting for deploying to heroku
```
$ git remote add heroku https://git.heroku.com/task-driver.git
$ git remote -v
```
## before deploying
If you have changed asset files, you should use the following command before you deploy to heroku:
```
$ docker-compose run web rails assets:precompile RAILS_ENV=production
```
## deploy to heroku
After you marged your chages into develop and master branches, push your changes to heroku at master branch.
```
$ git push heroku
```

## after deploying
### if you have changed database's table structure
```
$ heroku run rails db:migrate #migration after changed database setting
```