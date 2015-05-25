
## Customizing Tahi Cards

### Use Cases

1. Adding a new database table to Tahi
1. Update a field in an existing database table
1. Accessing metadata of a Paper (or any attr on an Ember Object)

#### Adding a new database table to Tahi

Create a migration within the Engine. `cd` into the engines directory `/engines/your_card`

```
cd engines/card_name

rails g migration migration_name
```


Update your migration file with the fields you want to create

```
class CreateSlackMessages < ActiveRecord::Migration
  def change
    create_table :slack_messages do |t|
      t.string :username
      t.text :message
      t.belongs_to :slack_task
      t.timestamps
    end
  end
end
```

Then, run the migration from the **Tahi Directory** (`cd` back up to /tahi)

```
rake db:migrate
```


#### Update a field in an existing database table
#### Accessing metadata of a Paper (or any attr on an Ember Object)


### [Custom Card Styles](#custom-card-styles)

When running `rake custom_cards`, you will be directed to this section.
This section provides more instruction about how to include styles from Custom Cards in Tahi. 


* add the card to the `addons` array in `/client/Brocfile.js`.
* ensure your styles in your Engine's Ember-CLI app or Ember-CLI  Addon are in `/app/styles/engine-name`
* ensure your scripts in your Engine's Ember-CLI app or Ember-CLI Addon are n `/app/Brocfile.js`
* Include styles from Custom Cards by adding the card to the `addons` array in `/client/Brocfile.js`



### Advanced Stuff

1. Permissions
1. Real-time Event Streaming
1. Emails
1. System-wide functionality