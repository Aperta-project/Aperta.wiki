#### Scope

The scope of this document assumes that you have a running instance of Tahi, 
and you want to install one or more Custom Task .gems into your instance.

#### Prerequisite

Also see [HOWTO: Create a Custom Card](https://github.com/Tahi-project/tahi/wiki/HOWTO:-Create-a-Custom-Task-Card)

#### Steps

1. add the .gem to your Gemfile
  ```
  gem 'tahi-custom-card'
  ```

1. run `rake custom_cards:install[card_name]`, which updates the `create_task_types.rb` file with a definition of the card,
   and then loads the new task into the `task_types` database table.
1. Add the custom Task to a Journal in the system, by performing the following steps: 
 1. go to any Journal's MMT /admin
 1. select a journal
 1. select an MMT
 1. add the custom task in any phase you'd like
 1. Save the Template
 
After saving the updated template... 
when you create your next paper in the Journal, 
it will inherit the MMT with the new task on it, and will be available to use.





### After installing a Tahi Custom Task .gem

Add the gem to Gemfile

    gem 'tahi_custom'

Modify `/app/assets/javascripts/application.js.erb` of the main Tahi application

    //= require tahi_custom/application

Mount the custom .gem (engine) in /config/routes.rb as 
    
    mount TahiCustom::Engine => '/'

Then, be sure to restart your server to ensure the changes to the Gemfile take effect.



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

-----


## Troubleshooting

When a custom Task is installed, 
it can create records in the "Tasks" table.  
Be sure that "type" field has the correct value.  
If not, you might get Rails STI (Single Table Inheritance) errors, or Ember model errors.