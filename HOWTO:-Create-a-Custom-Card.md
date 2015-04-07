## Tahi Custom Plugin and Task Generators

### Description

These two Rails Generators helps you create a custom Plugin and/or Tasks easily. A Plugin must have one or more Tasks, and a Task must belong to a Plugin.

## Instructions

See /lib/generators/tahi/plugins/USAGE
See /lib/generators/tahi/task/USAGE



----------
OLD STUFF BELOW

From the command line, within your Tahi project directory, type:

    rails generate task <task_name>

For this example, let's assume our custom task is named `hello_world`, so our command looks like:

    rails generate task hello_world

After typing the command above, you will be prompted with:
    
    What engine would you like to create? (To add to an existing engine, use the folder name, e.g. "standard_tasks") 

Accept the default location, unless you want to modify an existing engine (this is for advanced users and developers).

This creates a new Rails engine at `app/engines/<custom_engine_folder>`.  
For our example, this is `app/engines/hello_world`.  
The naming convention for the Card is `<task_name>Task`. The task_name gets [camel-cased](http://en.wikipedia.org/wiki/CamelCase), so
the example Card will be named `HelloWorldTask`. 
 
The generator task copies the necessary Tahi files into the Rails engine. The engine contains all the boilerplate code you need to get a 'Hello World' card up and going.
    
Then, you should see a bunch of files generated as part of generating a Rails engine:
   
```
create  README.rdoc
create  Rakefile
create  hello_world.gemspec
create  MIT-LICENSE
create  .gitignore
create  Gemfile
create  app
create  app/controllers/hello_world/application_controller.rb
create  app/helpers/hello_world/application_helper.rb
create  app/mailers
create  app/models
create  app/views/layouts/hello_world/application.html.erb
create  app/assets/images/hello_world
create  app/assets/images/hello_world/.keep
create  config/routes.rb
create  lib/hello_world.rb
create  lib/tasks/hello_world_tasks.rake
create  lib/hello_world/version.rb
create  lib/hello_world/engine.rb
create  app/assets/stylesheets/hello_world/application.css
create  app/assets/javascripts/hello_world/application.js
create  bin
create  bin/rails
run  bundle install
```
   
and,

```
create  engines/hello_world/app/models/hello_world/hello_world_task.rb
create  engines/hello_world/app/serializers/hello_world/hello_world_task_serializer.rb
create  engines/hello_world/app/assets/javascripts/hello_world/models/hello_world_task.js
create  engines/hello_world/app/assets/javascripts/hello_world/views/overlays/hello_world_overlay_view.js
create  engines/hello_world/app/assets/javascripts/hello_world/controllers/overlays/hello_world_overlay_controller.js
create  engines/hello_world/app/assets/javascripts/hello_world/serializers/hello_world_task_serializer.js
create  engines/hello_world/app/assets/javascripts/hello_world/adapters/hello_world_task_adapter.js
create  engines/hello_world/app/assets/javascripts/hello_world/templates/overlays/hello_world_overlay.hbs
```   

The files for the custom card have now been created at `app/engines/hello_world`.


### Install the gem into Tahi

[See the Install Docs][2] to learn how to install the custom Card gem for development.

### Develop your Gem

Build out the custom functionality for your custom Tahi Card, 
and be sure to add tests/specs!

### Build your Gem

Be sure to update your `.gemspec` file Author, Email, Description, and Summary. Then build the gem.

    gem build test_card.gemspec
    # test_card-0.1.1.gem is created in this directory

#### Publish your gem on [Rubygems.org][1]

    gem push test_card


If you've made it this far, you've published a Ruby gem and contributed to the Tahi Project :+1: 


[1]:http://guides.rubygems.org/command-reference
[2]:https://github.com/Tahi-project/tahi/wiki/HOWTO:-Install-a-Custom-Card