_WARNING: the flow is currently broken. Refer to [this bug](https://www.pivotaltracker.com/story/show/95671624) on tracker._

### Definitions
* Plugin: a Rails Engine that contains one or more Tasks. `tahi_standard_tasks` is a plugin. It is installed as a .gem.
* Task: lives inside of a Plugin. `register_decision_task` is a Task in the `tahi_standard_tasks` Plugin.

### Step by step to generating a Plugin and a Task
1. `rails g tahi:plugin tahi_plugin_name tahi_plugin_name` 
  (tahi_plugin_name does not require a path. The rake task determines where the .gem is, per the Gemfile)
2. `rake tahi:install_plugin\[../tahi_plugin_name\]`
  - _make sure to escape the square brackets in z shell._
3. `rails g tahi:task task_name tahi_plugin_name`
  - _the generator will automatically append “_task” to the end of the task name. “task_name” will become “task_name_task” in this case._
4. `cd` into the new task directory and push it up to a private repo under `github.com/tahi-project`.
5. You can now change the path to the plugin in the main repo’s `Gemfile` to a `git` reference. It might look something like this:
`gem ‘tahi_plugin_name’, git: “https://f11148f2df58b9d5966b2543f6a0d3c035985f88:x-oauth-basic@github.com/tahi-project/tahi_plugin_name”`

### Developing locally
1. clone the repo to an adjacent directory to tahi
2. change out the gem path in the `Gemfile` to the plugin's actual path on your computer
3. `bundle install`
4. After you update the plugin's master branch, make sure to change the gem's path back to `git` and run `bundle update`
5. It's critical to check in the main repo's `Gemfile.lock` after running `bundle update`.