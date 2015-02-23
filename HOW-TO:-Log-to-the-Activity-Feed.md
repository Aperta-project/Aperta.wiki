## Using the ActivityFeed model

ActivityFeed is a simple ActiveRecord model with the following parameters:

* `feed_name`: a string used to identify a classification of ActivityFeed (such as "manuscript", "workflow")
* `activity_key`: a string key used to identify what action was performed on what model.  The format should be "model.created"  Currently, this is intended for future-proofing unforeseen use-cases down the line.
* `subject`: the model itself (related polymorphically)
* `user`: the user performing the activity
* `message`: the message to be displayed on the activity feed

``` ruby
ActivityFeed.create(
  feed_name: 'manuscript',
  activity_key: 'paper.created',
  subject: paper,
  user: current_user,
  message: "Paper created"
)
```

:boom: