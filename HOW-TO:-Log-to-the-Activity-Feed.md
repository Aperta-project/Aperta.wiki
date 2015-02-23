## Using the ActivityFeed model

ActivityFeed is a simple ActiveRecord model with the following parameters:

* `feed_name`: a string used to identify a classification of ActivityFeed (such as "manuscript", "workflow")
* `activity_key`: a string key used to identify what action was performed on what model.  The format should be "model.action"  Currently, this is intended for future-proofing unforeseen use-cases.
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

Since we need to access the user model, we need to interface with the ActivityFeed model at the controller level.  This may be achieved by either calling a private method inline in controller actions, or using an `after_action` callback.

## Gotchas

Because of the way ActiveRecord implements dirty tracking, any checking for fields that have been updated should be done before a model has been updated or saved.  Waiting until `after_action` will be too late to see what fields have changed.

:boom: