#### Scope

The scope of this document assumes that you have a running instance of Tahi, 
and you want to install one or more Custom Task .gems into your instance.

#### Prerequisite

Also see [HOWTO: Create a Custom Card](https://github.com/Tahi-project/tahi/wiki/HOWTO:-Create-a-Custom-Task-Card)

#### Steps

1. add the .gem to your Gemfile
1. run the rake task 'custom_cards:install', which updates create_task_types.rb with a definition of the card, and then loads the new task into the "TaskTypes" table in the database.
1. Manually, go to any Journal's MMT /admin -> select a journal -> select an MMT -> add the custom task in any phase you'd like - Save the Template
1. Then... when you create your next paper in the Journal, it will inherit the MMT with the new task on it, and thus be available for you to use.
1. Enjoy!

