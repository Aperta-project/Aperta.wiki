Most new tasks will be part of an engine.  We'll use the `EthicsTask` in the `StandardTasks` engine as an example.
## Rails
* new task model at `engines/standard_tasks/app/models/standard_tasks/ethics_task.rb`
```ruby
module StandardTasks 
  class EthicsTask < Task
  end
end
```
* serializer for that model at `engines/standard_tasks/app/serializers/standard_tasks/ethics_task_serializer.rb`
```ruby
module StandardTasks
  class EthicsTaskSerializer < ::TaskSerializer
  end
end
```
* add the task type to `types` in app/services/task_services/create_task_types.rb

`{kind: "<TaskName>::Task", default_role: "author",   default_title: "<Task Title>"}`

## Ember
If your task will be in an engine, you should mimic the file structure for the main app
within your engine directories but also .add an extra level of nesting for the engine.  For the standard tasks engine
`assets/javascripts/models` should become `assets/javascripts/standard_tasks/models`, etc.

* make new task model in `engines/standard_tasks/app/assets/javascripts/standard_tasks/models/publishing_related_questions_task.js.coffee`
* make it extend the main ETahi Task model `ETahi.<card name> = ETahi.Task.extend()`

* make a new adapter for the task that extends `ETahi.TaskAdapter`.

* make a new serializer for the task that extends `ETahi.TaskSerializer`.

* make a controller for the overlay that extends `ETahi.TaskController`.

* make a view for the overlay that extends `ETahi.OverlayView`.  The base OverlayView
sets up a few key events and animates the overlay.

```coffeescript
ETahi.EthicsOverlayView = ETahi.OverlayView.extend
  templateName: 'standard_tasks/overlays/ethics_overlay'
  layoutName: 'layouts/overlay_layout'
```

* make a template for the overlay as specified in the view.
