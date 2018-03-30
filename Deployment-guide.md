# Deploying to Heroku

1. [Create](https://devcenter.heroku.com/articles/getting-started-with-ruby#set-up) a new heroku app
2. [Set](https://devcenter.heroku.com/articles/getting-started-with-ruby#define-config-vars) the required enviroment variables specified in `lib/tahi_env.rb` (note that the following step will define addon-specific env vars)
3. Run the following heroku (free) addon commands:
```console
heroku addons:create scheduler:standard
heroku addons:create sendgrid:starter
heroku addons:create pusher:sandbox
heroku addons:create rediscloud:30
heroku addons:create heroku-postgresql:hobby-dev --version="9.6"
```
5. Deploy! `git push heroku $YOUR_BRANCH`

(don't forget to enable your worker dyno)