#### Here's a list of Tahi Cards for System Inventory Purposes:

1. Task
1. PlosAuthors::PlosAuthorsTask
1. StandardTasks::CompetingInterestsTask
1. StandardTasks::DataAvailabilityTask
1. StandardTasks::EthicsTask
1. StandardTasks::FigureTask
1. StandardTasks::FinancialDisclosureTask
1. StandardTasks::PaperAdminTask
1. StandardTasks::PaperEditorTask
1. StandardTasks::PaperReviewerTask
1. StandardTasks::PublishingRelatedQuestionsTask
1. StandardTasks::RegisterDecisionTask
1. StandardTasks::ReportingGuidelinesTask
1. StandardTasks::ReviewerReportTask
1. StandardTasks::TaxonTask
1. StandardTasks::TechCheckTask
1. SupportingInformation::SupportingInformationTask
1. UploadManuscript::UploadManuscriptTask

## FAQ's for Tahi Cards

* Where are Cards Located in the codebase?
* What is the API for the Card framework?
 * How does a card know the metadata of a manuscript?  
 * How can a card notify another card?
 * Where do we store the history of actions done within cards?
 * What is the responsibility of the card? (it's own state, `completed`). What is not? (custom functionality that touches other objects, ie: `Paper`, `User`, etc.
 * How can cards write to the Tahi database so that subsequent cards can use the data?
