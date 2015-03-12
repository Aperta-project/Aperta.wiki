The purpose of this document is to note all the steps necessary to deploy the
Tahi application on Heroku.com.

## What is Tahi?

see the project [README][1]

#### High-level Technical Overview

Tahi is a web-application that requires the following:

* Heroku for web-application hosting
* Ruby 2.x and Rails 4.x for the web application and API
* Sidekiq for background jobs (eg: processing uploads, sending emails)
* Ember.js for the web-application's front-end
* PostgreSQL to store data (Users, Journals, Papers, Comments, etc.)
* Sendgrid for email
* Solr for search
* Redis for distributing data to end-users
* [Event Server written in Go][2]
  to distribute real-time events to many clients who are using web-browsers (Our Project)
* [iHat][5] for managing document conversions (Our Project)
 * OxGarage for document conversion
* Amazon S3 for storing file attachments

### Prerequisites before setting up all the pieces for the Tahi Application to run

1. Install Git if you haven't already: http://git-scm.com/downloads
  (you may have to update/install Xcode)
1. Install the [Heroku Toolbelt][4], a CLI tool for interacting with Heroku applications
1. [Configure a SSH key for Heroku][3]

#### Configure S3 Bucket

1. The app uses S3 to store uploads such as images, attachments, and so on. Tahi uploads to S3 directly from the browser, which requires the S3 bucket to have [CORS configured][6]. Use the AWS Management Console to [add/edit the CORS configuration](http://docs.aws.amazon.com/AmazonS3/latest/UG/EditingBucketPermissions.html) for the bucket. Here's the XML with the CORS settings we need:

        <?xml version="1.0" encoding="UTF-8"?>
        <CORSConfiguration xmlns="http://s3.amazonaws.com/doc/2006-03-01/">
            <CORSRule>
                <AllowedOrigin>*</AllowedOrigin>
                <AllowedMethod>PUT</AllowedMethod>
                <AllowedMethod>POST</AllowedMethod>
                <MaxAgeSeconds>3000</MaxAgeSeconds>
                <AllowedHeader>*</AllowedHeader>
            </CORSRule>
        </CORSConfiguration>

  You can also set the CORS settings using the command line; see the ["Configuring S3 direct uploads" section of the README](https://github.com/tahi-project/tahi#configuring-s3-direct-uploads) for details.

#### Configure an Event Server

1. [Deploy a separate event server][7] for this deployment.

#### Create and Configure a Heroku App

The following steps use Heroku Toolbelt commands. Many of them can also be accomplished using the web-based dashboard.

For each command below, remember to append `-a $APP_NAME` (if necessary).

1. Get the Tahi code from Github, then move into the tahi directory. In this guide we clone the code into `${HOME}/src`:

        cd ${HOME}/src
        git clone https://github.com/Tahi-project/tahi.git
        cd tahi

1. Create a new app in Heroku

        heroku apps:create $APP_NAME

1. Within the Tahi git repo, add a git remote for the new Heroku app (so you can push Tahi code out to Heroku)

        heroku git:remote -a $APP_NAME

  This creates a git remote named `heroku` to which you push when deploying.

1. Add addons to the Heroku app

        # PostgreSQL is the main datastore
        heroku addons:add heroku-postgresql

        # REDIS is used for coordinating background jobs
        heroku addons:add rediscloud

        # Sendgrid is used to distribute emails
        heroku addons:add sendgrid

        # Websolr provides Solr, used for in-app search
        heroku addons:add websolr

  Most of the addons above have a free option available. Websolr does not; the cheapest offering they have is $20/month as of this writing.

1. Enable a worker

        heroku ps:scale worker=1

  The worker is used to do work too expensive to do during a web request, such as processing uploads.

1. Use a 2x dyno

        heroku ps:resize web=2x

  Tahi quickly exhausts the memory available on a 1x web dyno.

1. Set required Heroku Environment (ENV) variables

  Apps on Heroku rely on environment variables for configuration. Any third party API keys, service URLs, or configurable email addresses are stored in environment variables.

  *Note*: You may want to copy & paste the commands below - a typo for any of these
  variables can prevent the app from running.

  - make sure that only `production` gems will be installed

          heroku config:set BUNDLE_WITHOUT="development test performance"

  - set a few environment variables which deal with the S3 bucket configured earlier

          # the credentials for the AWS account with access to the bucket
          heroku config:set AWS_ACCESS_KEY_ID=abc AWS_SECRET_ACCESS_KEY=123

          # the bucket name and region in which it resides
          heroku config:set S3_BUCKET=$S3_BUCKET_NAME AWS_REGION=us-west-1 # or us-east-1

          # the URL at which the bucket can be accessed
          heroku config:set S3_URL=https://$S3_BUCKET_NAME.s3.amazonaws.com

  - the URL and token for the event source server configured earlier

          # be sure to use `https`
          heroku config:set ES_URL=$EVENT_SERVER_URL ES_TOKEN=$EVENT_SERVER_TOKEN

  - set the email address used in the *From* field for emails Tahi sends out

          heroku config:set FROM_EMAIL=no-reply@example.com

  - set the iHat URL (used for document conversion)

          heroku config:set IHAT_URL=http://ec2-54-172-242-201.compute-1.amazonaws.com

  - the following must be set manually so the app knows how to access REDIS (just copy the command)

          heroku config:set REDIS_PROVIDER=REDISCLOUD_URL

  - the app will need its own secret token

          heroku config:set RAILS_SECRET_TOKEN=$(rake secret)

1. Set up the Tahi database

        heroku run rake db:setup
        heroku run rake data:create_task_types
        heroku run rake journal:create_default_templates


### Deployment

1. Deploy your version of Tahi to Heroku

        git push heroku master

  This can take a few minutes. (~20 minutes as of March 2015)

1. Verify installation by logging into your Tahi instance hosted at
  `https://$APP_NAME.herokuapp.com`

At this stage, your Heroku app should look like this when viewed on the web:

   [!['What Heroku should look like'](images/heroku.png)](images/heroku.png)

### References

- [Tahi README](https://github.com/Tahi-project/tahi/blob/master/README.md)

### Optional Configuration Settings

- Tahi can send analytics data to segment.io, provide the write key to do so

        heroku config:set SEGMENT_IO_WRITE_KEY=abc123

- if you're deploying a staging environment which you don't want to open up to the public, you can restrict access with [HTTP Basic Authentication](http://en.wikipedia.org/wiki/Basic_access_authentication); use the following environment variables to accomplish this

        # tell Rails to use the staging environment configuration
        heroku config:set RAILS_ENV=staging

        # set a basic auth username and password
        heroku config:set BASIC_HTTP_USER=foo BASIC_HTTP_PASSWORD=secret

        # all emails are sent to this address in staging
        heroku config:set MAILSAFE_REPLACEMENT_ADDRESS=tahi-howto@example.com


## When tearing down an Environment

Things to be sure to stop/wind-down when terminating an environment - taking it offline forever.
Basically, this is a list of dependencies.

* Heroku or EC2
* S3 Bucket
* IHAT
* Event Source (the Go! Server)
* PostGres
* Redis
* Sendgrid

Optional Services that may or may not exist in your Instance of Tahi.

* Google Analytics
* Segment.IO
* Bugsnag
* Mixpanel


[1]:https://github.com/Tahi-project/tahi/blob/master/README.md
[2]:https://github.com/Tahi-project/golang-eventsource
[3]:https://devcenter.heroku.com/articles/keys
[4]:https://toolbelt.heroku.com/
[5]:https://github.com/Tahi-project/iHat
[6]:http://docs.aws.amazon.com/AmazonS3/latest/dev/cors.html
[7]:https://github.com/Tahi-project/tahi-wiki/wiki/HOWTO:-Install-the-Go-Server-on-Heroku