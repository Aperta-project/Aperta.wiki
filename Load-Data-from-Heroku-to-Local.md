With Heroku's `PG Transfer` plugin installed, run the following command to import the Tahi Lean Workflow database to your local filesystem - _this will overwrite your local data_.

This also assumes your local Postgres username is `tahi` and your database is `tahi_development`

```
heroku pg:transfer -f HEROKU_POSTGRESQL_GOLD_URL -t postgres://tahi:@localhost/tahi_development -a tahi-lean-workflow
```