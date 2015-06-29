# Instances

* `tahi-staging` at https://staging.tahi-project.org/
  * **Staging**.
  * Deployed from CircleCI automatically, after a green build of the `master` branch.
* `tahi-lean-workflow` at https://lean-workflow.tahi-project.org/
  * **Production**.
  * Manual deployment.
* `tahi-demo` status unknown.
  * Manual deployment by push to `master`.
* `plos-currents` has been decommissioned.
  * Manual deployment by push to `master`.

# Security

All instances are protected by HTTP Basic Authentication. You can find the username & password by running `heroku config` on the desired application.

# Things to Keep in Mind

1. For production deployments, make sure a recent backup exists (recent as in yesterday).
1. Update the [Tahi Deployments][1] spreadsheet after a deploy with the SHA that was deployed, so we know exactly which one to revert to, if necessary.

[1]: https://docs.google.com/a/neo.com/spreadsheets/d/1Fsr7Ykl88TAyfAivKzc_WnqXv_k0fOHuxv_B1oPbM8Y/edit#gid=0