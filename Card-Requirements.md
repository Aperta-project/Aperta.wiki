## Requirements for Custom Tahi Cards

* Where do we store the history of actions done within cards?
* How does a card know the metadata of a manuscript?  
* How can a card notify another card?
* What is the responsibility of the card? (it's own state, `completed`). What is not? (custom functionality that touches other objects, ie: `Paper`, `User`, etc.
* How can cards write to the Tahi database so that subsequent cards can use the data?
