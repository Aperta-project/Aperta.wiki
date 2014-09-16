The purpose of this document is to not all the steps necessary to deploy Tahi to Heroku so a non-technical person can follow them.

This is a great place to start:
https://github.com/Tahi-project/tahi/blob/master/README.md

## What is Tahi?

Tahi is an academic research and editing platform designed around collaboration to support open science.

#### High-level Technical Overview

Tahi is a web-application that requires the following: Web Server on Heroku, running Ruby 2.1.2 and Rails 4.x, with Sidekiq, using Postgres, and Sengrid for mail. Tahi also relies on Redis, OxGarage for document conversion, Amazon S3 for storing attachments, and an Event Server written in Go to distribute events to many clients who are using web-browsers.

#### Setting up the Tahi stack

1. Create a new App in Heroku
   Enable the following Add-ons: Postgres, Redis Cloud, and Sendgrid
   Enable a worker thread for Sidekiq
   Set ENV variables for OX GARAGE
1. Get the Tahi code from Github
   git clone https://github.com/Tahi-project/tahi.git
   git remote add heroku https://github.com/<yourUserName>/tahi.git
1. Configure Amazon S3 (see README.md)
1. Deploy your version of Tahi to Heroku
   git push heroku master

Use the existing OxGarage instance.
Deploy a separate event server for this deployment as well.