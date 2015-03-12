# Tahi Deployment

We currently deploy to 4 environments regularly.

## Tahi-Staging

This deploys from CircleCI automatically, after a green build of the `master` branch.

## Tahi-Demo

This gets deployed every Week by the team

## Plos-Currents

This gets deployed every Week by the team

## Tahi-Lean-Demo

This gets deployed every Week by the team

### How to deploy

For example:

```
# To deploy to tahi-demo
git push tahi-demo master

# To deploy to plos-currents
git push currents master
```

### Things to Keep in Mind

1. migrations look to be run by Heroku, soo.. see #2
1. don't blow away data... so, make a copy of the database.. 
  or ensure it is being backed up.
  Heroku can make backups of data daily.  
  For a Production deployment like PLOS-Currents, be sure a recent backup exists (recent as in `yesterday`).
1. update the [Tahi Deployments][1] spreadsheet after a deploy with the SHA that was deployed, so we know exactly which one to revert to, if necessary.



[1]:https://docs.google.com/a/neo.com/spreadsheets/d/1Fsr7Ykl88TAyfAivKzc_WnqXv_k0fOHuxv_B1oPbM8Y/edit#gid=0