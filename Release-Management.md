## Process

### Visual Overview

http://www.agile.pics/gist/d08b046ecbb9dfbca546

## General Flow

1. Idea is discussed, a UI is designed, and a story is written
1. Story is vetted by the team
1. A pair picks up the story to implement
1. Automated tests are written for the feature, unit and integration
  * RSpec
  * Capybara/Selenium
  * QUnit
1. When a feature is complete, a pull request is issued for review
1. Each new pull request triggers a test run by Semaphore
1. Code is reviewed by at least two people, a senior dev, often by more
1. Branch is merged into master, tests run in Semaphore again
1. Every successful master build is automatically deployed to staging environment
1. On staging, the feature is tested by the developers, who mark it as delivered
1. The product owner validates the feature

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
* A revision is chosen, usually from around the end of the iteration
* A branch is made and undergoes more manual and automated testing
* Any hotfixes are applied
* The code is deployed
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