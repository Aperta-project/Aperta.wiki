# Introduction

A Tahi plugin consists of a Rails engine and an Ember add-on. It doesn't have any card by default as it just creates a Rails engine and an Ember add-on in a single directory. You can create a new Tahi plugin using the generator provided. The following command generates the plugin. 

Observe two things here: 

1. The last argument takes a path. It's recommended that you create new plugins in a separate directory.
2. Prefix your plugins with `tahi-`. Tahi plugins are detected by initializers so it's important that the gems are prefixed with `tahi-`. This helps in identifying all tahi plugins since they're prefixed by name. 

```sh
rails g tahi:plugin tahi-<plugin_name> ../tahi-<plugin_name>
```

### Generate a Hello World Tahi Plugin

For this example, we're going to create a custom Tahi plugin called `tahi-hello_world`. Again, by prefixing `tahi-`, we make sure that the plugin is detected correctly when we install this plugin as a gem.

From the root of tahi, execute the following command:

`rails generate tahi:plugin tahi-hello_world ../tahi-hello_world`

After you run the command, you should see the following output: 

```
      create
      create  README.rdoc
      create  Rakefile
      create  tahi-hello_world.gemspec
      create  MIT-LICENSE
      create  .gitignore
      create  Gemfile
      create  app
      create  app/.DS_Store
      create  app/controllers/tahi/hello_world/.DS_Store
      create  app/controllers/tahi/hello_world/application_controller.rb
      create  app/controllers/.DS_Store
      create  app/helpers/tahi/hello_world/application_helper.rb
      ...
Using railties 4.2.2
Using sprockets-rails 2.3.2
Using rails 4.2.2
Using tahi-hello_world 0.0.1 from source at .
      ...
      create  hello_world/client/index.js
      create  hello_world/client/package.json
```

The generator here does the following three things:

1. It generates a Rails engine in the given path. Internally, it uses the generator that Rails provides. 
2. It bundles the gems in that engine.
3. It generates a barebones Ember add-on. This is the last section of the output above. The ember app lives in the client directory.

After generating, we'll finish installing the engine by adding it to `Gemfile`, the Rails router, and stylesheet.

### Install the gem

adding the following to the end of our `Gemfile`:

```ruby
gem 'tahi-hello_world', path: "~/code/tahi-hello_world"
```

Since the plugin doesn't have any cards, nothing will visibly change in Tahi yet. 

### Include the stylesheet

Add the following to Tahi's `app/assets/stylesheets/application.scss`:

```css
@import 'tahi/hello_world/application';
```

You can omit including the above if you don't intend to have custom styling in your plugin. It's recommended to use the existing style guide as much as possible.

### Mount the Engine's router

Add the following in Tahi's `config/routes.rb`:

```ruby
  mount Tahi::HelloWorld::Engine => "/api"
```

You can omit adding the above line if you don't intend to add to have custom routes specifically for your engines. You only need it if you wish to have custom API endpoints for your plugin.