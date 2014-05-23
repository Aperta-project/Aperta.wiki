Steps for creating brand new engine: 
---------------------------------------
`rails plugin new engines/standard_tasks --full —mountable —skip-test-unit`
- Set up spec directory
- engine.rb config setup
- Add gem dependency in engine level gemspec file
  - Example: `s.add_development_dependency 'rspec-rails'`

In parent app
=============
- Add engine as a gem in root Gemfile
  - `gem 'standard_tasks', path: 'engines/standard_tasks'` OR
  - `gem 'supporting_information', path: 'engines/supporting_information'`
- require js files on bottom of application.js sprocket
  - `//= require standard_tasks/application`
  - `//= require supporting_information/application`

For single task engines
=======================
##Javascript
- create `/adapters` folder in the js folder inside engine, add task adapter to `supporting_information_task_adapter.js.coffee`
  - `ETahi.SupportingInformationTaskAdapter= ETahi.TaskAdapter.extend()`
- create `/serializers` folder in js folder inside engine, add task serializer to `supporting_information_task_serializer.js.coffee`:
  - `ETahi.SupportingInformationTaskSerializer = ETahi.TaskSerializer.extend()`
- add paper model dependencies if any:
  - `supportingInformationFiles: DS.hasMany('supportingInformationFile')`
- related handlebars templates need to live in the parent app for now, this is because ember-rails doesn't support multiple template sources.
- Sass stylesheet will also need to live in the parent app for now, this is because we use Bourbon as our mixin library, and that requires us to depend on `@import` rather than `require`
  - `@import 'overlays/supporting_information_overlay'`

##Rails
- Whitelist the task type in `VALID_TASK_TYPES` in `app/models/journal.rb`
- If the task type should be included in the default manuscript manager template, add it to `app/services/default_manuscript_manager_template_factory.rb` in the appropriate phase. All metadata tasks go under Submission Data.
- Routes, for now, need to stay in the parent application's `config/routes.rb`
- If there are migrations in the engine, run the `rake supporting_information:install:migrations` to copy the migrations over to the parent app.
- Add the Ember controller, model, and view files inside the engine.
- The naming convention for isolated task engines is: `SupportingInformation::Task`, related models for that task can be `SupportingInformation::Thing`.
- The serializer for the task in the engine should inherit from `::TaskSerializer`
- You may need to override the new task's `active_model_serializer` method.
- Add all page objects in `engine_path/spec/support/pages/*` like you normally would. Remove `spec_helper`, so you have access to the parent app's `spec_helper`, and thus the page objects.
See SupportingInformation Engine PR for example: https://github.com/Tahi-project/tahi/pull/166/files

Lastly, don't forget to update all references of the task in the parent app!!!!!!!!

#If you're migrating an existing task into an engine
- make sure to modify `lib/tasks/task_migration.rake` and run `rake data:migrate_namespacing` to ensure task data stays consistent.

For task bundles
================
After 
- Move model file over
  - In order for model file to autoload, it must be under a namespaced folder under   
  - "engines/standard\_tasks/models/standard\_tasks/blah_task.rb"

Changes in root app
-------------------
- In `journal.rb`, add task class in `VALID_TASK_TYPES`.
- In `DefaultManuscriptManagerTemplateFactory`, add task class to the desired phase.

Specs
------
- Make sure to run all specs (root spec folder and engine spec folder)
  - run `rspec .` or `rspec spec engines`
- Move: model, change class names.
- Change class names in `phase_spec.rb` in the 'tasks' describe block.
- Change `card_name` in presenter spec in the let block.

For module testing from within the engine (ignore for now)
----------------------------------------------------------
- http://viget.com/extend/rails-engine-testing-with-rspec-capybara-and-factorygirl
- Rakefile setup
- `bundle exec rake app:db:migrate`
- `bundle exec rake app:db:test:prepare`

TO copy the migrations from engines to the parent app: rake railties:install:migrations