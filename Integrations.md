This project integrates with other systems at runtime:

#### Core Services

* iHat

#### Third-party Services

* NED (a PLoS system)
* Salesforce


#### Salesforce

Upon the submission of a Manuscript,
a `Manuscript__c` record is created in Salesforce,
and, if the Manuscript has a Billing Card,
a `Case` record is also created in Salesforce.

If the `POST` to Salesforce fails,
the `Case` record can be re-run with the command,
`rake plos_billing:retry_salesforce_case_from_paper[@paper_id]`.

For example:

`rake plos_billing:retry_salesforce_case_from_paper[123]`






------
## References

### Salesforce

* https://github.com/heroku/databasedotcom
* https://github.com/richardvanhook/databasedotcom-guide