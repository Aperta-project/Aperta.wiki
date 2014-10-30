#### Scope

The scope of this document assumes that you have a running instance of Tahi, 
and you want to install one or more Custom Task .gems into your instance.

#### Prerequisite

* Read [HOWTO: Create a Custom Task Card](https://github.com/Tahi-project/tahi-wiki/wiki/HOWTO:-Create-a-Custom-Task-Card)

#### Instructions

The process of developing the .gem is slightly different than installing an existing .gem.

###### While Developing the .gem

    gem 'tahi_hello_world',      path: 'engines/tahi_hello_world'

###### For installing a third party .gem

1. add the .gem to your Gemfile

    gem 'tahi_hello_world'

1. run `bundle install` to install the .gem (the .gem must be installed locally, or available on Rubygems.org)

Then, be sure to restart your server to ensure the changes to the Gemfile take effect.

###### In any case

1. run `rake custom_cards:install[card_name]`, which creates the new task in the `task_types` database table and updates `routes.rb`, `application.js.erb`, and `application.css.scss`.
1. Add the custom Task to a Journal in the system, by performing the following steps: 
 1. navigate to the Admin section, which is the `/admin` path
 1. select a Journal
 1. select an Manuscript Manager Template (MMT)
 1. add the Custom Task in any phase you'd like
 1. save the Template
 
After saving the updated template, the Custom Task will be available for the next Paper that uses the Manuscript Manager Template from the previous step.

### Troubleshooting

When a custom Task is installed, 
it can create records in the "Tasks" table.  
Be sure that "type" field has the correct value.  
If not, you might get Rails STI (Single Table Inheritance) errors, or Ember model errors.