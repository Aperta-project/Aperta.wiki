``` ruby
ActivityFeed.create(
  feed_name: 'manuscript',
  activity_key: 'participation.created',
  subject: participation.paper,
  user: current_user,
  message: "Added Contributor: #{participation.user.full_name}"
)
```

:boom: