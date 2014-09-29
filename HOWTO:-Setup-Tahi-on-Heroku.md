The purpose of this document is to not all the steps necessary to deploy the Tahi application on Heroku.com.

Please ensure you have read the Tahi project [README](https://github.com/Tahi-project/tahi/blob/master/README.md) file before proceeding.

## What is Tahi?

Tahi is an academic research and editing platform designed around collaboration to support open science.

#### High-level Technical Overview

Tahi is a web-application that requires the following: Web Server on Heroku, running Ruby 2.1.2 and Rails 4.x, with Sidekiq, using Postgres, and Sengrid for mail. Tahi also relies on Redis, OxGarage for document conversion, Amazon S3 for storing attachments, and an Event Server written in Go to distribute events to many clients who are using web-browsers.

#### Setting up the Tahi stack

1. Create a new App in Heroku
   - Enable the following Add-ons: Postgres, Redis Cloud, and Sendgrid
   - Enable a worker thread for Sidekiq
1. Set Heroku ENV variables   
   ```
   Set ENV variables for OX GARAGE
   AWS_ACCESS_KEY_ID
   AWS_SECRET_ACCESS_KEY
   DATABASE_URL (Set by Heroku)
   DEFAULT_FROM_EMAIL=tahi-demo+no-reply@example.com (TODO: remove due to probably not in use anymore)
   DEFAULT_MAILER_URL=tahi-demo.herokuapp.com (This matches your Heroku domain)
   ES_URL=http://tahi-eventsource.herokuapp.com (Pointed at an existing Event Server URL for now)
   FROM_EMAIL=tahi-demo+no-reply@example.com (Required)
   HEROKU_POSTGRESQL_ROSE_URL (Setup by Heroku's Postgres Add-on)
   IHAT_URL=http://ec2-54-193-185-100.us-west-1.compute.amazonaws.com:3000/
   MAILSAFE_REPLACEMENT_ADDRESS=tahi-howto@example.com
   NEW_RELIC_LICENSE_KEY=optional, if you use New Relic
   RAILS_ENV=staging or production (caution: know what you're doing here, or ask for help)
   RAILS_SECRET_TOKEN (generate from your local/dev machine with 'rake secret')
   REDISCLOUD_URL (Set by Heroku's Redis Cloud Add-on)
   REDIS_PROVIDER=REDISCLOUD_URL (Note: Set this yourself. Redis requires it, and Heroku doesn't set it)
   S3_BUCKET (See Amazon S3 Setup(README))
   S3_URL (See Amazon S3 Setup(README))
   SENDGRID_PASSWORD (Set by Heroku's Sengrid Add-on)
   SENDGRID_USERNAME (Set by Heroku's Sengrid Add-on)
   ```

1. Get the Tahi code from Github
   ```
   git clone https://github.com/Tahi-project/tahi.git
   git remote add heroku https://github.com/<yourUserName>/tahi.git
   ```
1. Configure Amazon S3 (see README.md)
   Be sure you have the proper credentials for a KEY and SECRET_KEY - http://docs.aws.amazon.com/general/latest/gr/getting-aws-sec-creds.html
1. Deploy your version of Tahi to Heroku
   ```
   git push heroku master
   ```

Use the existing OxGarage instance.
[Deploy a separate event server](https://github.com/Tahi-project/tahi/wiki/HOWTO:-Install-the-Go-Server-on-Heroku) for this deployment as well.

#### Troubleshooting

I've found that simply restarting Heroku doesn't work - either by changing a Heroku environment variable, or by running `heroku restart -a <app_name>`.  Instead, be sure to re-push your project to Heroku.