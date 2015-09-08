### Context

Cards are central to Tahi's Design.
Cards are designed for chunkable work, 
and are designed to be a light-touch overlay
for users to complete Jobs-to-be-Done.

### UI

Tahi Card UI is built with Ember.js as an ember-cli addon.

Cards in Tahi share a basic template,
and the body of a Card contains
the custom functionality that most 
Designers and Developers will work with/within.

Cards have the following items in their Templates:

* header
  * with card title
  * close button
* body (where custom stuff goes)
* discussion section
* footer
  * with Following component
  * close button

### Backend

Cards inherit from the base Task class (to be changed to Card class) and follows the [single-table-inheritance](http://api.rubyonrails.org/classes/ActiveRecord/Inheritance.html) pattern.  The backend is a Rails engine, and is
responsible for the data model and system triggers behind a Card.

### API

* #after_update - implement this method within your custom Card's model to do specific things
* #on_card_completed? - returns true if the Card's 'Completed' checkbox is checked. This is useful for changing the state of the Card's UI, or sending a message to trigger another system behavior.

### Code

What files are necessary? And where does the code live?

See [Creating a Tahi Plugin][1] for more info on the files that are necessary (and created) for a Card, for now.

### Tools

We've created specific generators to generate tahi plugins and cards. It's a good idea to use the generator for creating the boilerplate necessary to build a new card.


[1]:https://github.com/Tahi-project/tahi/wiki/HOWTO:-Create-a-Tahi-Plugin