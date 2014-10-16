The purpose of this document is to note all the steps necessary to deploy the
Tahi application on Heroku.com.

## What is Tahi?

Tahi is a web-based academic research, editing, and publishing platform designed
to support open science through collaboration.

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
* (Our Project) [Event Server written in Go](https://github.com/Tahi-project/golang-eventsource)
  to distribute real-time events to many clients who are using web-browsers

### Set up all the pieces for the Tahi Application to run

1. Install Git if you haven't already: http://git-scm.com/downloads
  (you may have to update/install Xcode)
1. Install the [Heroku Toolbelt](https://toolbelt.heroku.com/)
1. [Configure a SSH key for Heroku](https://devcenter.heroku.com/articles/keys)
1. Get the Tahi code from Github
       git clone https://github.com/Tahi-project/tahi.git

At this point, you should have the Tahi codebase downloaded locally.

### Deployment

1. Create a new App in Heroku

1. Add a Git remote for Heroku (so you can push Tahi code out to Heroku)

        # find the Git URL on the Heroku App 'Settings' page
        git remote add heroku <YOUR-GIT-URL>

1. Deploy your version of Tahi to Heroku

  From within your application's directory. (Get to the directory from the
  Terminal using `cd tahi`)

        cd tahi
        git push heroku master
        # this can take a few minutes because it is ~50mb

1. Configure your Heroku App
   - Enable the following Add-ons: Postgres, Redis Cloud, Sendgrid, and WebSolr
   - Enable a 'worker' Dyno for Sidekiq
   - Specify a 2x Dyno (not 2 Dynos, but a 2x, instead of a 1x)
   - Your Heroku App should like:

   [!['What Heroku should look like'](images/heroku.png)](images/heroku.png)

1. Configure Amazon S3
   - Follow the instructions in the "Configuring S3 direct uploads" section of
    [README.md](https://github.com/tahi-project/tahi#configuring-s3-direct-uploads)
   - Be sure you have the [proper credentials](http://docs.aws.amazon.com/general/latest/gr/getting-aws-sec-creds.html) for a KEY and SECRET_KEY:
   - And create an S3-bucket for this deployment.

1. Set Heroku Environment (ENV) variables

  In Heroku, click the project's Settings. Under 'Config Variables', click 'Reveal
  Config Vars', and make the changes below, then click 'Save'.

  *Note*: You may want to copy & paste these names - a typo for any of these
  variables can prevent the App from running. We also recommend that you print
  this guide.

       Set ENV variables for OX GARAGE
       AWS_ACCESS_KEY_ID=your_aws_access_key_id
       AWS_REGION=us-west-1  # or us-east-1
       AWS_SECRET_ACCESS_KEY=your_aws_secret_access_key
       BASIC_HTTP_PASSWORD= (only use for 'Staging' environments)
       BASIC_HTTP_USER= (only use for 'Staging' environments)
       DATABASE_URL (Set by Heroku.  If not, grab this from your the PostgreSQL Add-on page in Heroku)
       DEFAULT_MAILER_URL=tahi-demo.herokuapp.com (Set by Heroku - This matches your Heroku domain)
       ES_URL=https://tahi-eventsource.herokuapp.com (Pointed at an existing Event Server URL for now. Be sure to use 'https')
       ES_TOKEN=(a random string that matches the 'TOKEN' env variable of the Event Stream server. Use 'rake secret' to generate)
       FROM_EMAIL=tahi-demo+no-reply@example.com (Required)
       HEROKU_POSTGRESQL_ROSE_URL (Setup by Heroku's Postgres Add-on)
       IHAT_URL=http://ec2-54-193-185-100.us-west-1.compute.amazonaws.com:3000/
       LANG= (Set by Heroku)
       MAILSAFE_REPLACEMENT_ADDRESS=tahi-howto@example.com
       NEW_RELIC_LICENSE_KEY=(optional. Set by Heroku if you use New Relic)
       NEW_RELIC_LOG=(optional. Set by Heroku if you use New Relic)
       RACK_ENV=staging or production (caution: know what you're doing here, or ask for help)
       RAILS_ENV=staging or production (caution: know what you're doing here, or ask for help)
       RAILS_SECRET_TOKEN (generate a secret from your local/dev machine with 'rake secret')
       REDISCLOUD_URL (Set by Heroku's Redis Cloud Add-on)
       REDIS_PROVIDER=REDISCLOUD_URL (Note: Set this yourself. Redis requires it, and Heroku doesn't set it)
       S3_BUCKET (See Amazon S3 Setup(README))
       S3_URL (See Amazon S3 Setup(README))
       SEGMENT_IO_WRITE_KEY=(optional, if you use Segment.io for Analytics)
       SENDGRID_PASSWORD (Set by Heroku's Sendgrid Add-on)
       SENDGRID_USERNAME (Set by Heroku's Sendgrid Add-on)

1. [Deploy a separate event server](https://github.com/Tahi-project/tahi/wiki/HOWTO:-Install-the-Go-Server-on-Heroku)
  for this deployment.

1. To setup the Tahi database, do the following:
 * run `rake db:setup` on Heroku, which looks like:
`heroku run rake db:setup -a <HEROKU_APP_NAME>`
 * run `heroku run rake data:create_task_types`
 * run `heroku run rake journal:create_default_templates`

1. Verify installation by logging into your Tahi instance hosted at
  `https://<YOUR-APP-NAME>.herokuapp.com`

### Notes

We are currently using an existing OxGarage instance with IHAT.
[Deploy a separate event server](https://github.com/Tahi-project/tahi/wiki/HOWTO:-Install-the-Go-Server-on-Heroku)
for this deployment as well.

### References

Please ensure you have read the Tahi project
[README](https://github.com/Tahi-project/tahi/blob/master/README.md) file before
proceeding.

### Troubleshooting

I've found that simply restarting Heroku doesn't work -
either by changing a Heroku environment variable,
or by running `heroku restart -a <app_name>`.
To get your changes to show, push new code to Heroku. "restart" does not work.
To make an empty commit, do `git commit --allow-empty -m "Trigger deploy"`
