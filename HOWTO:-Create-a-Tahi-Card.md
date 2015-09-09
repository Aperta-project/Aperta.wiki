By this point, you have created a plugin, and now want to add a card. If you haven't yet done so, follow the [guide here](https://github.com/Tahi-project/tahi/wiki/HOWTO:-Create-a-Tahi-plugin) first.

A Tahi plugin can have one or more cards. You can repeat the following instructions to create multiple cards in the same plugin. Here's the command you'd run to create a card:

```
rails generate tahi:task <card-name> tahi-<plugin-name>
```

### Generate a sample task

Since we're continuing from the previous guide, we are assuming you have a `tahi-hello_world` plugin installed as a gem. Our custom task is named `hello_science`, so our command looks like:

```
rails generate tahi:task hello_science tahi-hello_world
```

To create our custom task within `tahi_standard_tasks`, which will be part of the 'Core' cards, use the command:

```
rails generate tahi:task hello_science tahi_standard_tasks
```

The above command won't work if you don't have the gem in the Gemfile or it doesn't use the path option. After typing the command above, you will see the following output:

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

The naming convention for the Card is `<task_name>Task`. The task_name gets [camel-cased](http://en.wikipedia.org/wiki/CamelCase), so the example Card will be named `HelloScienceTask`. 
 
The generator copies the necessary files into the Rails engine. The engine contains all the boilerplate code you need to get the card up and going. It generates a Rails model, serializer, and policy, along with Ember adapter, controller, and model. It also adds the task you're creating as a task type in all journals in your Tahi database.

At this point, start a server for Tahi and you should be able to add a new card in the Workflow page. Upon opening the card, you'll see sample text from `../tahi-hello_world/client/app/templates/overlays/hello-science.hbs`. 