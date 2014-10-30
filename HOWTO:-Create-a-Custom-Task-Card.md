## Tahi Card Generator

### Description

This Rails Generator helps you create a custom Task easily.

## Instructions

From the command line, within your Tahi project, type:

    rails generate task <task_name>
    
This creates a new Rails engine at `/app/engines/<custom_engine_folder>`.
The naming convention for the Task is `<task_name>Task` (eg: 'TestTask' would result in TestTaskTask... so leave off "Task").
If you specify anything besides `standard_tasks`.
It will also copy the basic Tahi files into the engine (mostly Ember.js files).    

You will be prompted with:
    
    What engine would you like to create? (To add to an existing engine, use the folder name, e.g. "standard_tasks") 
    
Important: Be sure to enter a folder name. This is the directory where your custom engine will live:

    /app/engines/<custom_engine_folder>


Then, you should see a bunch of files generated as part of generating a Rails engine:
   
```
create  README.rdoc
create  Rakefile
create  test_task.gemspec
create  MIT-LICENSE
create  .gitignore
create  Gemfile
create  app
create  app/controllers/test_task/application_controller.rb
create  app/helpers/test_task/application_helper.rb
create  app/mailers
create  app/models
create  app/views/layouts/test_task/application.html.erb
create  app/assets/images/test_task
create  app/assets/images/test_task/.keep
create  config/routes.rb
create  lib/test_task.rb
create  lib/tasks/test_task_tasks.rake
create  lib/test_task/version.rb
create  lib/test_task/engine.rb
create  app/assets/stylesheets/test_task/application.css
create  app/assets/javascripts/test_task/application.js
create  bin
create  bin/rails
```
   
and,

```
create  engines/standard_tasks/app/models/standard_tasks/<task_name>_task.rb
create  engines/standard_tasks/app/serializers/standard_tasks/<task_name>_task_serializer.rb
create  engines/standard_tasks/app/assets/javascripts/standard_tasks/models/<task_name>_task.js
create  engines/standard_tasks/app/assets/javascripts/standard_tasks/views/overlays/<task_name>_overlay_view.js
create  engines/standard_tasks/app/assets/javascripts/standard_tasks/controllers/overlays/<task_name>_overlay_controller.js
create  engines/standard_tasks/app/assets/javascripts/standard_tasks/serializers/<task_name>_task_serializer.js
create  engines/standard_tasks/app/assets/javascripts/standard_tasks/adapters/<task_name>_task_adapter.js
create  engines/standard_tasks/app/assets/javascripts/standard_tasks/templates/overlays/<task_name>_overlay.hbs
```   

The files for the custom task card have now been created.

### Build your Gem

Be sure to update your .gemspec file Author, Email, Description, and Summary. Then build the .gem.

    gem build test_task.gemspec
    # test_task-0.1.1.gem is created in this directory

#### Publish your .gem on [Rubygems.org][1]

    gem push test_task


And you're set.


[1]:http://guides.rubygems.org/command-reference
