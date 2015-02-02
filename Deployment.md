# Tahi Deployment

We currently deploy to 3 environments regularly.

## Tahi-Staging

This deploys from Semaphore automatically, after a Green Master build.

## Tahi-Demo

This gets deployed every Week by the team

## Plos-Currents

This gets deployed every Week by the team

### How to deploy

For example:

```
git push tahi-demo master

git push currents master
```

### Things to Keep in Mind

1. migrations look to be run by Heroku, soo.. see #2
1. don't blow away data... so, make a copy of the database.. 
  or ensure it is being backed up.
  Heroku can make backups of data daily.  
  For a Production deployment like PLOS-Currents, be sure a recent backup exists (recent as in `yesterday`).
1. consider noting the SHA for existing deployments, so we know exactly which one to revert to
