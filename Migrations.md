# Migrations
## Non-data migrations

We use [standard](http://guides.rubyonrails.org/v3.2/migrations.html#creating-a-migration) rails migrations for database needs. Since our can't functionally setup from migrations alone, we load from `db/schema.rb` when setting up a new database.

## Data Migrations
Similar to regular migrations, to generate the migration file run `rails g data_migration your_migration_name`. Note that your migration will require a rake task, which you should place in `lib/tasks/data_migration/`. We use `lib/data_transformation/base.rb` as a launch point for data migration tasks, it provides a central structure that facilitates debugging and testing migration code.