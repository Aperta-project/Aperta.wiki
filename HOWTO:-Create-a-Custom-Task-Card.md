## Tahi Card Generator

### Description

This Rails Generator helps you create a custom Task easily.

## Instructions

From the command line, within your Tahi project, type:

    rails generate task <task_name>
    
This creates a new Rails engine at `/app/engines/<custom_engine_folder>`.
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

    create  engines/standard_tasks/app/models/standard_tasks/<task_name>_task.rb
    create  engines/standard_tasks/app/serializers/standard_tasks/<task_name>_task_serializer.rb
    create  engines/standard_tasks/app/assets/javascripts/standard_tasks/models/<task_name>_task.js
    create  engines/standard_tasks/app/assets/javascripts/standard_tasks/views/overlays/<task_name>_overlay_view.js
    create  engines/standard_tasks/app/assets/javascripts/standard_tasks/controllers/overlays/<task_name>_overlay_controller.js
    create  engines/standard_tasks/app/assets/javascripts/standard_tasks/serializers/<task_name>_task_serializer.js
    create  engines/standard_tasks/app/assets/javascripts/standard_tasks/adapters/<task_name>_task_adapter.js
    create  engines/standard_tasks/app/assets/javascripts/standard_tasks/templates/overlays/<task_name>_overlay.hbs
    insert  app/services/task_services/create_task_types.rb

The files for the custom task card have now been created.


### Build your Gem

Be sure to update your .gemspec file Author, Email, Description, and Summary. Then build the .gem.

    gem build test_task.gemspec

----------

Now, run the rake task to install your custom card into the database:

    rake data:create_task_types

This runs through the 'create_task_types.rb' file and creates your custom Task in the database's `Task` table.

Add the custom engine .gem to the Tahi Gemfile

    gem 'tahi_custom',            path: 'engines/tahi_custom'

Run `bundle install`

  You will get the following error if you don't edit the .gemspec file that is in your new Engine, but its okay... Just wanted to make you aware.


    tahi_custom at /tahi/engines/tahi_custom did not have a valid gemspec.
    This prevents bundler from installing bins or native extensions, but that may not affect its functionality.
    The validation message from Rubygems was:
    "FIXME" or "TODO" is not an author


Note: You'll need to be an admin to add the Task to a Card

  * go into a Journal `/admin/journals/:id`. Then, go to its Manuscript Manager Template (MMT) and edit the template.
  * add your Task/Card to the MMT. 
  * Save

Now you will see the Custom Card in the next Paper that you create that uses the MMT.  Tip: make sure the MMT that you modify is in the correct Journal.


### After installing a Tahi Custom Task .gem

Add the gem to Gemfile

    gem 'tahi_custom'

Modify `/app/assets/javascripts/application.js.erb` of the main Tahi application

    //= require tahi_custom/application

Mount the custom .gem (engine) in /config/routes.rb as 
    
    mount TahiCustom::Engine => '/'

Then, be sure to restart your server to ensure the changes to the Gemfile take effect.


## Troubleshooting

When a custom Task is installed, 
it can create records in the "Tasks" table.  
Be sure that "type" field has the correct value.  
If not, you might get Rails STI (Single Table Inheritance) errors, or Ember model errors.