#### Scope

The scope of this document assumes that you have a running instance of Tahi, and you want to install one or more Custom Card gems into your instance.  The gem could be A) one that you are developing, or B) an existing Tahi Card gem.

#### Prerequisite

* Read [HOWTO: Create a Custom Card][1]

#### Instructions

The process of developing and installing a custom gem is slightly different than installing an existing gem.

###### (A) While Developing the gem

1. add the gem to your Gemfile, eg:

    `gem 'tahi_hello_world', path: 'engines/tahi_hello_world'`

If you [generated a custom card][1], the gem should be created by default in the `app/engines/` directory. The `path` argument specifies the location of your custom gem. 


### NPM Link your Tahi Card during Development

To install the Ember-CLI side of a card, like Tahi-Standard-Cards, you can do the following:

1. download the git repo
   for example tahi-standard-cards into ~/workspace/tahi-standard-cards
1. from within the repo, type `npm link`
   this creates a `tahi-standard-cards` link
1. from the `tahi/client` directory, type `npm link tahi-standard-cards`
1. restart your server
1. after any change to a file in `tahi-standard-cards`, restart your server
1. you're working from a card repo!

###### (B) For installing an existing/third-party gem

1. add the gem to your Gemfile, eg:

    `gem 'tahi_hello_world'`

1. run `bundle install` to install the gem.

-------

###### Install the custom Card into Tahi

At this point, you should:

* be developing a custom Card, and it is located in `app/engines/<your_card_directory>`; or
* using an existing Tahi Card gem

1. run `rake custom_cards:install[card_name]`, which updates `routes.rb`, `application.js.erb`, and `application.css.scss`, which are necessary for the custom card to work properly.
1. Add `"ember-addon": { "paths": ["./../engines/card_name/client"] }` where `card_name` is the name of  your card
1. restart the server
1. Add the custom Card to a Journal in the system, by performing the following steps: 
 1. navigate to the Admin section, which is the `/admin` path
 1. select a Journal
 1. select an Manuscript Manager Template (MMT)
 1. add the Custom Card in any phase you'd like
 1. save the Template
 
After saving the updated template, the Custom Card will be available for the next Paper that uses the Manuscript Manager Template from the previous step.

Give it a try! Create a new Paper in a Journal above. Your custom Card should now be available.

To develop beyond this `HelloWorld` example, consider checking out the Tahi Sample Card Tutorial/Repo at  https://github.com/Tahi-project/tahi-sample-card.

### Troubleshooting

When a custom Card is installed, it can create records in the "Tasks" table. Be sure that "type" field has the correct value. If not, you might get Rails STI (Single Table Inheritance) errors, or Ember model errors.


[1]:https://github.com/Tahi-project/tahi/wiki/HOWTO:-Create-a-Custom-Card