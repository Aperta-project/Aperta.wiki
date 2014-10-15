The purpose of this document is to note all the steps necessary to deploy the Tahi application on Heroku.com.

## What is Tahi?

Tahi is a web-based academic research, editing, and publishing platform designed to support open science through collaboration.

#### High-level Technical Overview

Tahi is a web-application that requires the following:

* Heroku for web-application hosting
* Ruby 2.x and Rails 4.x for the web application and API
* Sidekiq for background jobs (eg: image and attachment uploads)
* Ember.js for the web-applications front-end
* PostgreSQL to store data (eg: Users, Journals, Papers, Comments)
* Sendgrid for email
* Solr for search
* Redis for distributing data to end-users
* (Our Project) [IHAT](https://github.com/Tahi-project/iHat) for managing document conversions
 * OxGarage for document conversion
* Amazon S3 for storing file attachments
* (Our Project) [Event Server written in Go](https://github.com/Tahi-project/golang-eventsource) to distribute real-time events to many clients who are using web-browsers

### Set up all the pieces for the Tahi Application to run

1. Install Git if you haven't already: http://git-scm.com/downloads (you may have to update/install Xcode)
1. Install the [Heroku Toolbelt](https://toolbelt.heroku.com/)
1. Get the Tahi code from Github

    ```
    git clone https://github.com/Tahi-project/tahi.git
    ```

At this point, you should have the Tahi codebase downloaded locally.

## Deployment

1. Create a new App in Heroku (Note: be sure you have pushed your repo to Github
   - Enable the following Add-ons: Postgres, Redis Cloud, and Sendgrid
   - Enable a 'worker' Dyno for Sidekiq
   - Your app should look like this when you're done:

   !['What Heroku should look like'](images/heroku.png)

1. Add a Git remote for Heroku (so you can push Tahi code out to Heroku)

    # find the Git URL on the Heroku App 'Settings' page
    git remote add heroku <YOUR-GIT-URL> 

The purpose of this document is to note all the steps necessary to deploy the Tahi application on Heroku.com.

## What is Tahi?

Tahi is a web-based academic research, editing, and publishing platform designed to support open science through collaboration.

#### High-level Technical Overview

Tahi is a web-application that requires the following:

* Heroku for web-application hosting
* Ruby 2.x and Rails 4.x for the web application and API
* Sidekiq for background jobs (eg: image and attachment uploads)
* Ember.js for the web-applications front-end
* PostgreSQL to store data (eg: Users, Journals, Papers, Comments)
* Sendgrid for email
* Solr for search
* Redis for distributing data to end-users
* (Our Project) [IHAT](https://github.com/Tahi-project/iHat) for managing document conversions
 * OxGarage for document conversion
* Amazon S3 for storing file attachments
* (Our Project) [Event Server written in Go](https://github.com/Tahi-project/golang-eventsource) to distribute real-time events to many clients who are using web-browsers

### Set up all the pieces for the Tahi Application to run

1. Install Git if you haven't already: http://git-scm.com/downloads (you may have to update/install Xcode)
1. Install the [Heroku Toolbelt](https://toolbelt.heroku.com/)
1. Get the Tahi code from Github

    ```
    git clone https://github.com/Tahi-project/tahi.git
    ```

At this point, you should have the Tahi codebase downloaded locally.

## Deployment

1. Create a new App in Heroku

1. Add a Git remote for Heroku (so you can push Tahi code out to Heroku)

    # find the Git URL on the Heroku App 'Settings' page
    git remote add heroku <YOUR-GIT-URL> 

1. Deploy your version of Tahi to Heroku

From within your application's directory. (Get to the directory from the Terminal using `cd tahi`)

    cd tahi
    git push heroku master

1. Configure your Heroku App
   - Enable the following Add-ons: Postgres, Redis Cloud, and Sendgrid
   - Enable a 'worker' Dyno for Sidekiq
   - Your Heroku App should like:

   !['What Heroku should look like'](images/heroku.png)

1. Configure Amazon S3 (see README.md)
   Be sure you have the proper credentials for a KEY and SECRET_KEY: 
   http://docs.aws.amazon.com/general/latest/gr/getting-aws-sec-creds.html

1. Set Heroku Environment (ENV) variables

In Heroku, click the project's Settings. Under 'Config Variables', click 'Reveal Config Vars', and make the changes below, then click 'Save'.

   ```
   Set ENV variables for OX GARAGE
   AWS_ACCESS_KEY_ID=your_aws_access_key_id
   AWS_SECRET_ACCESS_KEY=your_aws_secret_access_key
   DATABASE_URL (Set by Heroku)
   DEFAULT_MAILER_URL=tahi-demo.herokuapp.com (Set by Heroku - This matches your Heroku domain)
   ES_URL=http://tahi-eventsource.herokuapp.com (Pointed at an existing Event Server URL for now)
   FROM_EMAIL=tahi-demo+no-reply@example.com (Required)
   HEROKU_POSTGRESQL_ROSE_URL (Setup by Heroku's Postgres Add-on)
   IHAT_URL=http://ec2-54-193-185-100.us-west-1.compute.amazonaws.com:3000/
   MAILSAFE_REPLACEMENT_ADDRESS=tahi-howto@example.com
   NEW_RELIC_LICENSE_KEY=(optional, if you use New Relic)
   RAILS_ENV=staging or production (caution: know what you're doing here, or ask for help)
   RAILS_SECRET_TOKEN (generate from your local/dev machine with 'rake secret')
   REDISCLOUD_URL (Set by Heroku's Redis Cloud Add-on)
   REDIS_PROVIDER=REDISCLOUD_URL (Note: Set this yourself. Redis requires it, and Heroku doesn't set it)
   S3_BUCKET (See Amazon S3 Setup(README))
   S3_URL (See Amazon S3 Setup(README))
   SEGMENT_IO_WRITE_KEY=(optional, if you use Segment.io for Analytics)
   SENDGRID_PASSWORD (Set by Heroku's Sendgrid Add-on)
   SENDGRID_USERNAME (Set by Heroku's Sendgrid Add-on)
   ```

### Notes

We are currently using an existing OxGarage instance with IHAT.
[Deploy a separate event server](https://github.com/Tahi-project/tahi/wiki/HOWTO:-Install-the-Go-Server-on-Heroku) for this deployment as well.

### References

Please ensure you have read the Tahi project [README](https://github.com/Tahi-project/tahi/blob/master/README.md) file before proceeding.

### Troubleshooting

I've found that simply restarting Heroku doesn't work -
either by changing a Heroku environment variable,
or by running `heroku restart -a <app_name>`.  
Instead, be sure to re-push your project to Heroku.

1. Deploy your version of Tahi to Heroku

From within your application's directory. (Get to the directory from the Terminal using `cd tahi`)

    git push heroku master

1. Configure Amazon S3 (see [README.md][tahi-readme])
   Be sure you have the proper credentials for a KEY and SECRET_KEY - http://docs.aws.amazon.com/general/latest/gr/getting-aws-sec-creds.html

[tahi-readme]:https://github.com/Tahi-project/tahi/blob/master/README.md

1. Set Heroku Environment (ENV) variables

In Heroku, click the project's Settings. Under 'Config Variables', click 'Reveal Variables', and make the changes below, then click 'Save'.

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
   S3_BUCKET (See Amazon S3 Setup([README.md][tahi-readme]))
   S3_URL (See Amazon S3 Setup([README.md][tahi-readme]))
   SENDGRID_PASSWORD (Set by Heroku's Sendgrid Add-on)
   SENDGRID_USERNAME (Set by Heroku's Sendgrid Add-on)
   ```

### Notes

We are currently using an existing OxGarage instance with IHAT.
[Deploy a separate event server](https://github.com/Tahi-project/tahi/wiki/HOWTO:-Install-the-Go-Server-on-Heroku) for this deployment as well.

### References

Please ensure you have read the Tahi project [README](https://github.com/Tahi-project/tahi/blob/master/README.md) file before proceeding.

### Troubleshooting

I've found that simply restarting Heroku doesn't work -
either by changing a Heroku environment variable,
or by running `heroku restart -a <app_name>`.  
Instead, be sure to re-push your project to Heroku.
