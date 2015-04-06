## Notifications in Tahi

* What are Notifications in Tahi?
* What can trigger a Notification?
* How can Notifications be subscribed to?


##### Notes:

`TahiNotifier`

```
TahiNotifier.subscribe 'paper::revised' do |name, payload|
  # specific behavior for paper, the payload should have a paper ID
  # Task.find(type: "YourTaskType", paper_id: payload[:paper_id]).each do |task|
  #   task.do_something
  # end
end
```