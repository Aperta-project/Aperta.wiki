The purpose of this document is to outline the general vocabulary and concepts of the Tahi Project.

#### Tahi Data Models

The canonical list of models is available in [/app/models](https://github.com/Tahi-project/tahi/tree/master/app/models)

* Journal
* Paper
* User
 * User Roles:
  * Editor
  * Reviewer
  * Custom Roles
* Journal Role
* Paper Role
* Participant

`JournalRole` has the following responsibilities:

- Access Saved Searches (that become flows)
- Access to Flow Manager, Workflow
- Adds to lists in “Assign Role” card's dropdown for the journal, if one exists.

`PaperRole` has direct relationship to the paper. And is created via the `Assign...` cards

`Participant` has the following responsibilities:

- Access to the task she's a participant of.
- Access the paper

#### Sections of the Tahi Application

* Admin Side - /admin
* Public Side - /


#### Notes

Admin Stuff:

* Manuscript Manager Templates - a Journal has 1 or more Manuscript Manager Templates (MMT). MMT's are like Kanban boards, and have 1 or more Phases (across the page, as columns), with 1 or more Tasks (down each Phase).
* Tasks - Tasks are also known as Cards, and represent a unit of work to be done.  Tasks are also customizable, and Developers can [create custom Tasks](HOWTO:-Create-a-Custom-Task-Card)


Application Level

* Style Settings



### What is the Surface Area of the Tahi Application?

The app exposes a set of fixed and dynamic URL's.

Fixed URL's can be listed in an array.

Dynamic URL's often follow common patterns like RESTful resource paths or variances due to query-strings.

### Auto Screenshot

1. Navigate across pages.
1. Perform actions on pages. 
1. Capture Screenshots of sub-states.

Cross Reference with `User Flows`.

`User Flows` span across one or more pages and states.  (Could be different interactions on 1 page, or it could be interactions across pages, or any combination - but it should be clearly annotated.

------

### UI Elements

### UI Components

### Layouts & Sections

### Behavior


------


### Personas

* Admin
 * Create a New Journal
 * Create a new Role
 * Create a new MMT
 * Specify a DOI for a Journal
 * Use the Flow Manager to manage Tasks for multiple Papers
* Author
 * Create a new Paper
 * Add Contributors to a Paper
 * Download a Paper (as .pdf, .docx, .epub, .latex)
 * Complete cards for a Paper [Supporting Info, Figures, Authors]
 * Submit a Paper
 * Use the Paper's Flow Manager to manage Tasks for 1 Paper
* Editor
 * Complete Tech Check Task
 * Complete Financial Review Task
* Reviewer
 * Complete a Reviewer Card
* Collaborator
 * Comment on a Task
* All Users
 * Create an Account
 * Login


### High-level Features

* Paper Creation & Editing
* Kanban Workflow (MMTs & Flows & Phases & Tasks)
* Admin Permission-ings

### Tech Stack

* iHat
* Event Streaming
* Segment.io


----

### Adam's Demo Flow

TODO: A script should be written to exercise and screenshot this flow:

* show dash (plus nav)
* create paper
* upload docx
* upload figures
* download pdf epub
* show contributors +add
* click thru to workflow
* move cards on workflow
* show tech check
* add review thru reviewer card
* open admin
* open journal
* add role
* associate user to role
* add new journal
* show flow manager
* add column to flow manager


### Things to Document

* 50,000ft overview (Tahi, Plugins, Go Server, Ember, Rails)
* Data Model
* Project conventions (Sub-classed cards, Ember patterns)
* iHat server configuration