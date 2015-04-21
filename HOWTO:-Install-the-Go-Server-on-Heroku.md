### Dependencies (for Mac OSX Mavericks+)

1. brew install go
1. brew install mercurial

### Pushing to Heroku

1. `go get github.com/kr/godep` (without Mercurial, this will fail)
   this clones the repo into $GOPATH/src
1. `heroku create -b https://github.com/kr/heroku-buildpack-go.git`
   this creates a new Heroku App with a random name.  Note! Do this step instead of creating an app through Heroku's UI and specifying BUILDPACK_URL manually.
1. `cd $GOPATH/src/github.com/tahi-project/golang-eventsource/`
1. `git remote add heroku HEROKU_GIT_URL`
1. `git push heroku master`
1. `heroku config:set ES_TOKEN=token123`

Then, be sure to set the `ES_URL` environment variable to the Heroku URL for this Event Server *minus the trailing slash*, e.g. `https://silly.herokuapp.com`

### Reference

* http://mmcgrana.github.io/2012/09/getting-started-with-go-on-heroku.html