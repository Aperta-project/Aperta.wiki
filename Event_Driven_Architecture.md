# Event Driven Architecture

## General Behavior

The event driven architecture introduced by  APERTA-11765 - Build event
driven behavior core Closed  is simple at its core.

1.  Event names are registered in the `Event` class
2.  `Behavior` records are added to the database with event\_names that
    correspond to those registered events
3.  An `Event` is triggered in Aperta, maybe in response to something
    like an `AASM` state change, with a specific event name.
4.  The `Event` class queries the DB for any Behaviors with an
    event\_name that matches that triggered name, and invokes them
5.  Behaviors all implement a `call` method to run specific behavior. 

![](attachments/55542889/55542890.png){height="400"}

## AASM Transitions

On top of the general behavior, Aperta implements more specific
functionality. Any class including the `AASMTriggerEvent` can
call `register_events!` to register events for all of its AASM
transitions. The `Paper` class does this, registering the following
events:

paper.state\_changed.unsubmitted
paper.state\_changed.initially\_submitted
paper.state\_changed.invited\_for\_full\_submission
paper.state\_changed.submitted
paper.state\_changed.checking
paper.state\_changed.in\_revision
paper.state\_changed.accepted
paper.state\_changed.rejected
paper.state\_changed.published
paper.state\_changed.withdrawn

In an `after_transition` hook, the paper will create a
new `StateChangeEvent` and `trigger` it.  `StateChangeEvent` is a
subclass of `Event` that creates a proper event name from an AASM
state.  The sequence diagram below shows how the system can send an
email based on a paper state change.  `SendEmailBehavior` is
a `Behavior` subclass that will send an email with a specified letter
template.

![](attachments/55542889/55542891.png)
