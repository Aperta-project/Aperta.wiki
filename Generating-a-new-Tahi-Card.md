```
rails g tahi:plugin hello_world ../hello_world
      create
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
```

```
rake tahi:install_plugin\[../hello_world\]

No migration task found for this card. If you add migrations for hello_world in in the future, you can install migrations with hello_world:install:migrations.
bundle exec rake data:create_task_types
updated config/routes.rb
updated app/assets/stylesheets/application.scss
For more information on how to Customize Tahi Cards, visit: https://github.com/Tahi-project/tahi/wiki/HOWTO:-Customizing-Custom-Cards#custom-card-styles
```