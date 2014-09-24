## Tahi Card Generator

### Description

This Rails Generator helps you create a custom Task easily.

From the command line, within your Tahi project, type:

    rails generate task <task_name>

    # You will be prompted with:
    What engine would you like to create? (To add to an existing engine, use the folder name, e.g. "standard_tasks") 
    # Be sure to enter a folder name! This is the directory where your custom engine will live. `/app/engines/<custom_engine_folder>`


Then, you should see...
   a bunch of files generated as part of generating a Rails engine (TODO: Cite the files)

And, you should see...

    create  engines/standard_tasks/app/models/standard_tasks/<task_name>_task.rb
    create  engines/standard_tasks/app/serializers/standard_tasks/<task_name>_task_serializer.rb
    create  engines/standard_tasks/app/assets/javascripts/standard_tasks/models/<task_name>_task.js
    create  engines/standard_tasks/app/assets/javascripts/standard_tasks/views/overlays/<task_name>_overlay_view.js
    create  engines/standard_tasks/app/assets/javascripts/standard_tasks/controllers/overlays/<task_name>_overlay_controller.js
    create  engines/standard_tasks/app/assets/javascripts/standard_tasks/serializers/<task_name>_task_serializer.js
    create  engines/standard_tasks/app/assets/javascripts/standard_tasks/adapters/<task_name>_task_adapter.js
    create  engines/standard_tasks/app/assets/javascripts/standard_tasks/templates/overlays/<task_name>_overlay.hbs
    insert  app/services/task_services/create_task_types.rb

## Instructions

* run the Tahi Custom Task generator `rails g task <task_name>`
  be sure to specify the folder! Note: using 'standard_tasks' is easiest
  This creates a new Rails engine at /app/engines/<custom_engine_folder> if you specify anything besides 'standard_tasks".
  It will also copy the basic Tahi files into the engine (mostly Ember)
  And, it will add a line to 'create_task_types.rb' file with information about your Custom Task. Tahi needs this for the next step.
* run rake data:create_default_task_types
  This runs through the 'create_task_types.rb' file and creates your custom Task in the database's `Task` table.
* add the engine to the Gemfile
`gem 'tahi_custom',            path: 'engines/tahi_custom'`
* run `bundle install`
You will get the following error if you don't edit the .gemspec file that is in your new Engine, but its okay... Just wanted to make you aware.


tashi_custom at /Users/neo/workspace/tahi/engines/tashi_custom did not have a valid gemspec.
This prevents bundler from installing bins or native extensions, but that may not affect its functionality.
The validation message from Rubygems was:
  "FIXME" or "TODO" is not an author



* then, mount the engine in the main app's /config/routes.rb file (see upload_manuscript in the routes.rb file as an example)
`mount TahiCustom::Engine => '/', as: 'TODO: ????'`
* modify the engine's /db/migration with some code (TODO: cite the code)

```ruby
  initializer :append_migrations do |app|
      unless app.root.to_s == root.to_s
        config.paths["db/migrate"].expanded.each do |path|
          app.config.paths["db/migrate"].push(path)
        end
      end
    end
```
* require the `<task_name>/application` javascript into your main app's javascript, `app/assets/javascripts/application.js.erb` (so the engine's client-side ember models will be picked up.
`//= require tashi_custom/application`
* need to be an admin to add the Task to a Card
  * go into a Journal. go to its Manuscript Manager Template then edit it.
  * add your Task/Card to the MMT. save
    Now you will see the Custom Card in the next Paper that you create that uses the MMT.  So make sure the MMT that you modify is in the correct Journal.



### Weird Troubleshooting Things

When a custom Task is installed, it can create records in the "Tasks" table.  Be sure that "type" field has the correct value.  If not, you might Rails STI (Single Table Inheritance) errors, or Ember model errors.



### After installing a Tahi Custom Task .gem

* add the gem to Gemfile
* modify application.js.erb of the main application
* mount the custom .gem (engine) in /config/routes.rb as `mount TashiCustom::Engine => '/', as: 'standard_tasks2'`

* restart your server 