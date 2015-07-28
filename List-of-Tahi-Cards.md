#### Here's a list of Tahi Cards for System Inventory Purposes:

1. Task
1. PlosAuthors::PlosAuthorsTask
1. TahiStandardTasks::CompetingInterestsTask
1. TahiStandardTasks::CoverLetterTask
1. TahiStandardTasks::DataAvailabilityTask
1. TahiStandardTasks::EthicsTask
1. TahiStandardTasks::FigureTask
1. TahiStandardTasks::FinancialDisclosureTask
1. TahiStandardTasks::PaperAdminTask
1. TahiStandardTasks::PaperEditorTask
1. TahiStandardTasks::PaperReviewerTask
1. TahiStandardTasks::PublishingRelatedQuestionsTask
1. TahiStandardTasks::RegisterDecisionTask
1. TahiStandardTasks::ReportingGuidelinesTask
1. TahiStandardTasks::ReviewerRecommendationsTask
1. TahiStandardTasks::ReviewerReportTask
1. TahiStandardTasks::ReviseTask
1. TahiStandardTasks::SupportingInformationTask
1. TahiStandardTasks::TaxonTask
1. TahiUploadManuscript::UploadManuscriptTask
1. PlosBioTechCheck::ChangesForAuthorTask
1. PlosBioTechCheck::FinalTechCheckTask
1. PlosBioTechCheck::InitialTechCheckTask
1. PlosBioTechCheck::RevisionTechCheckTask
1. PlosBioInternalReview::EditorsDiscussionTask
1. PlosBilling::BillingTask
1. Tahi::AssignTeam::AssignTeamTask


## FAQ's for Tahi Cards

* Where are Cards Located in the codebase?
* What is the API for the Card framework?
 * How does a card know the metadata of a manuscript?  
 * How can a card notify another card?
 * Where do we store the history of actions done within cards?
 * What is the responsibility of the card? (it's own state, `completed`). What is not? (custom functionality that touches other objects, ie: `Paper`, `User`, etc.
 * How can cards write to the Tahi database so that subsequent cards can use the data?
