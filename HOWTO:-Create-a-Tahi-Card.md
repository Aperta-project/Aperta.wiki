By this point, you have created a plugin, and now want to add a card. If you haven't yet done so, follow the [guide here](https://github.com/Tahi-project/tahi/wiki/HOWTO:-Create-a-Tahi-plugin) first.

A Tahi plugin can have one or more tasks. You can repeat the following instructions to create multiple cards in the same plugin. Here's the command you'd run to create a card:

```
rails generate tahi:task <card-name> tahi-<plugin-name>
```


Since we're continuing from the previous guide, we are assuming you have a `tahi-hello_world` plugin installed as a gem. Our custom task is named `hello_science`, so our command looks like:

```
rails generate tahi:task hello_science tahi-hello_world
```

_The above command won't work if you don't have the gem in the Gemfile or it doesn't use the path option._

After typing the command above, you will see the following output:

```
      create  hello_world/app/models/tahi/hello_world/hello_science_task.rb
      create  hello_world/app/serializers/tahi/hello_world/hello_science_task_serializer.rb
      create  hello_world/app/policies/tahi/hello_world/hello_science_tasks_policy.rb
      ...
         run  ember generate tahi-task hello_science /Users/rizwanreza/code/tahi-hello_world from "./client"
      ...
  create ../../tahi-hello_world/client/app/adapters/hello-science-task.js
  create ../../tahi-hello_world/client/app/controllers/overlays/hello-science.js
  create ../../tahi-hello_world/client/app/models/hello-science-task.js
      ...
        rake  data:create_task_types
      ...
```

The naming convention for the Card is `<task_name>Task`. The task_name gets [camel-cased] http://en.wikipedia.org/wiki/CamelCase), so the example Card will be named `HelloScienceTask`. 
 
The generator copies the necessary files into the Rails engine. The engine contains all the boilerplate code you need to get the card up and going. 
   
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