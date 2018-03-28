# Aperta Review Apps

When a PR is made in github, a hook will create a Heroku review app for
PO acceptance.

**NOTES**:

**Migrations**: when new commits are added to the PR branch with pending
migrations, they will NOT be run automatically:

You will need to run them manually:

>     heroku run rake db:migrate --app tahi-staging-pr-1900
>     heroku restart --app tahi-staging-pr-1900
