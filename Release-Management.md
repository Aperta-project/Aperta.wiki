## Process

### Visual Overview

http://www.agile.pics/gist/d08b046ecbb9dfbca546

## Weekly

1. On a weekly basis, the Tahi team prepares for an IPM to clarify and prioritize work to be discussed at IPM
1. On a weekly basis, the Tahi team has an IPM to schedule work for an iteration
1. On Monday, just after the IPM, the Release Lead (Ryan W) meets with the Product Manager (Adam H) to assess the readiness of `master` branch to be released.
 * TODO: What if the branch is not ready to be released?
  * If a branch is not deemed suitable for a release, due T
1. Push latest Tahi `master` to `tahi-demo` and `plos-currents`.  Also deploy iHat, as necessary.

## Ongoing

1. On a daily basis, the Tahi team works from the Backlog, completing stories, from top-to-bottom.

## At Release Time

TODO:
* Ensure necessary rake tasks are documented somewhere (TODO) - for example, after a specific commit.
* Update Deployments Spreadsheet with the latest info.
* Ensure rake tasks are run
* Ensure production loads
* Mark the release in New-Relic
* Notify the Slack Channel

### Assimilating Feedback
1. Handle User Feedback from multiple sources:
 * Respond to Users within 2 days.
 * Create the appropriate stories in Tracker. (the more detail and business rationale, the better)
 * Ensure Tracker Stories are re-prioritized appropriately, with the PM.
1. Measure the number of reported bugs
  * How many bugs are known and unknown? 
  * How many bugs are tested and not tested?
1. Ensure all bugs have regression tests in place