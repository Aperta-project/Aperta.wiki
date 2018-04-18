## DDL (Non-data) migrations

We use [standard](http://edgeguides.rubyonrails.org/active_record_migrations.html) rails migrations. We load from `db/schema.rb` when setting up a new database.

## Data Migrations
Similar to typical migrations. To generate the migration file run `rails g data_migration your_migration_name`. The migration will require a rake task, which you must place in `lib/tasks/data_migration/`. `lib/data_transformation/base.rb` provides a central structure that facilitates debugging and testing migration code.