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
   and then loads the new task into the `TaskTypes` database table.
1. Add the custom Task to a Journal in the system, by performing the following steps: 
 1. go to any Journal's MMT /admin
 1. select a journal
 1. select an MMT
 1. add the custom task in any phase you'd like
 1. Save the Template
 
After saving the updated template... 
when you create your next paper in the Journal, 
it will inherit the MMT with the new task on it, and will be available to use.
