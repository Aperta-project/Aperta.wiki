# Email templating

-   -   [Introduction](#Emailtemplating-Introduction)
-   [Domain glossary](#Emailtemplating-Domainglossary)
-   [Resources](#Emailtemplating-Resources)
-   [Tickets](#Emailtemplating-Tickets)
-   [First Implementation
    Considerations](#Emailtemplating-FirstImplementationConsiderations)
-   [Contexts and Scenarios to
    Come](#Emailtemplating-ContextsandScenariostoCome)
    -   [Aperta Email Templating
        Status](#Emailtemplating-ApertaEmailTemplatingStatus)

## Introduction

The goal of the email templating system is to move existing hard-coded
email text into the database. The end users (staff) will have the
ability to change the templates to suit the current business needs and
messaging. To ensure a robust system, there are concepts to codify and
plans to make. Here we have the notes and decisions from planning
sessions and implementation work.

Please remember that this is a Wiki and editable. If you find a mistake,
do not hesitate to correct it!

## Domain glossary

*Template* - a stream of text containing static content and
{{merge.fields}}.

-   Technically this is the template source that is compiled to create a
    Liquid::Template. 
-   Liquid compiles the template source and then renders it with data
    coming from a Scenario object. It replaces merge fields with values
    derived from that scenario. 

*Merge Field* - an identifier that can be put into a template, to be
replaced when the template is rendered.

-   The value of the merge field is retrieved by calling the merge field
    as a method on the TemplateScenario object that is passed in to the
     template render method.
-    A merge field can represent a chain of method calls, dot delimited.
     example: `{{ manuscript.editor.last_name }}`

**Scenario** - Identifies the list of available merge fields that can be
used in a template.

-   Passed to Liquid::Template.render()
-   Contains multiple contexts that are relevant to the given use case.
-   Generic scenarios can handle most cases
    -   these include ManuscriptScenario, ReviewerReportScenario, and
        InvitationScenario
-   Specialized scenarios can be created to handle data that would not
    be useful in a general scenario
    -   such as tech check sendback reasons

*Context* - a class that provides data to replace merge fields when a
template is rendered.  Scenarios are composed of Contexts.

-   Inherits from Liquid::Drop to facilitate lazy loading of data.

*Use Case - *a conceptual location or action in the application where a
liquid *template* will be rendered.

-   This is considered "downstream" usage and does not modify the
    template itself.
-   This may occur in a user-facing view, where for example the template
    might be rendered and then edited by staff before being sent. 
-   Or it could be a background job that sends emails without review

## Resources

-   [Liquid markup documentation](https://shopify.github.io/liquid/)
    -   To see a lot of this on a single page: [Liquid for
        Designers](https://github.com/Shopify/liquid/wiki/Liquid-for-Designers)
-   [Liquid rubydoc](http://www.rubydoc.info/gems/liquid)
-   Important Liquid classes that we use directly: 
    -   [Liquid::Template](http://www.rubydoc.info/gems/liquid/Liquid/Template) -
        Compiles template source and renders it in a scenario.
    -   [Liquid::Drop](http://www.rubydoc.info/gems/liquid/Liquid/Drop) -
        The base class for our TemplateContext.  It is an alternative to
        using a simple Hash as a context. It's methods are lazy-loaded.
-   [Email Template Administration for
    Users](Email_Template_Administration)

## Tickets

-   Email Templating 1 Epic  APERTA-8187 - Email Templating 1 Open
-   Email Templating 2 Epic  APERTA-10323 - Email Templating 2 Open

## First Implementation Considerations

The first implementation in Aperta was completed in APERTA-9857. 

The implementation is broken into two major parts – defining Contexts
and Scenarios.  The latter are the collections of top-level merge fields
that will exist for a template writer. If a staff person wants to have a
template say "{{ [journal.name](http://journal.name) }}", then the
\`journal\` object needs to reside at the top-level of the scenario (or
environment) passed into the render function.  These scenarios will be
built on root objects available in the respective templating workflows. 

In this first step, two scenarios covering two main use cases:
\`PaperReviewerScenario\` and \`RegisterDecisionScenario\`.  These
provide the data for the reviewer invitation and decision letter
templates respectively.  The reviewer invitation is used when inviting
reviewers to the paper. The rendered template is sent to a user.  The
decision letter is similar and has a rendered body sent to the user.
These two are also different from others we will find in the system
because the rendered template bodies are presented to a staff user in
Aperta before sending. This means that for these cases, the rendered
template may be interactively modified (without changing the template)
before sending to the user.

For the templating system (Liquid) to traverse down the object
relationships, contexts need to be added that wrap the underlying
models. \`Invitation\`, for example, will have an \`InvitationContext\`
that wraps the underlying \`invitation.paper\` in a \`PaperContext\`.
 These expose the available data to the renderer. In many cases, this is
easy and straightforward. In some, there is a bit of processing to do so
that the data is easy to grab and use for the template authors.

All of these contexts stem from a base, \`TemplateContext\`. This
provides a bit of metaprogramming to whitelist attributes and make the
data available to the template. As we move forward, this can be expanded
to provide discoverability of which "merge fields" can be used on the
templates. It is easy to imagine how this would contribute to the front
end through either a palette of available merge fields or even
auto-completion in the template editor.

This initial implementation was about installing Liquid and making the
templates render correctly. We will have some follow-on work to put the
templates into the database and make them viewable and editable.

  

Current Questions and Concerns

1.  Keep existing mailer views?
    1.  Most templates are body sections?
    2.  Templatize 'to' and 'subject' fields? not 'to' only 'subject'
2.  How do we allow HTML in templates?
    1.  When do they get sanitized/rendered? Taken care of by tinymce
        stuff
3.  How do we provide dummy data for template writers?
    1.  Show a preview of the fields they used. Keep sample data (in
        table or code in class)
    2.  Show the whole email through the view
4.  How/when do we validate templates? validate at template-edit-time
    that the user used available merge fields.
    1.  Documentation of Liquid's error
        modes: <http://www.rubydoc.info/gems/liquid/file/README.md>
5.  How do we message on template errors?
    1.  Do we need to let it render (in a broken way) sometimes for
        debug?
6.  How do we organize templates for selection and editing? Trifecta:
    each letter\_templates row will belong to a scenario, optionally
    specify a "type" (ex decision verdict), and template name.
7.  Keep items like accept/decline in the mailer view?
8.  We need to collect and present errors that happen when an email is
    rendered in the background.

There may also be concerns around permissions. Do we need to change
contexts/scenarios/templates based on permissions anywhere? 

## Contexts and Scenarios to Come

Building from the Emails sent from Aperta page, we have a table in the
Appendix Section with some notes about the contexts and scenarios around
the current mailers. But first, let's discuss how to integrate with the
mailers. Most (all?) of these mailers have associated views.

The implemented scenarios have one major feature in common – the mailer
views are just thin wrappers around a given body. The decision letters
share a mailer, but swap out the body contents for the appropriate
messaging. Several of the other mailing situations rely more on some of
the elements in the view for the content. For uniformity (and to take
full advantage of the templates), we may want to make most of the mailer
views act like shells where we can insert a message body.  For
specialized cases like invitations, we will maybe want to keep the links
(accept/decline) in the view and not push that to the template side.

 A list of emails to be converted (scenarios created) follows – broken
down by recipient and function.

1.  To Admins
    1.  Services
        1.  FTP Uploader
        2.  Billing Salesforce
        3.  Notify Author of Changes Service
    2.  Events
        1.  Feedback
        2.  Paper Withdrawl
        3.  Invitation Accepted
        4.  Invitation Declined
2.  To Users
    1.  Invitations  
        1.  Invite Reviewer \* 
        2.  Invite Editor \*
    2.  Collaborations
        1.  Create Collaboration
    3.  Discussions
        1.  User Mention
        2.  Add Participant
    4.  Paper Status Change
        1.  Notify Creator (author)
        2.  Notify Coauthor
        3.  Initial Decision
        4.  Register Decision \* 
        5.  Changes for Author

Appendix

### Aperta Email Templating Status

<table>
<thead>
<tr class="header">
<th><p><strong>Mailers</strong></p></th>
<th>Scenario</th>
<th>Migration Priority</th>
<th>Scenario Needed?</th>
<th>Scenario Notes</th>
<th>Context Elements</th>
<th><p>Recipient</p></th>
<th><p>Sender</p></th>
<th><p>Called by</p></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><p><strong>reviewer_mailer.rb</strong></p>
<p>notify_invited</p></td>
<td>Invitation</td>
<td><ul>
<li>1</li>
<li>2</li>
<li>3</li>
</ul></td>
<td><br />
</td>
<td><br />
</td>
<td><p>Journal</p>
<p>Manuscript (Paper)</p>
<p>Invitation</p>
<p>Invitee (User)</p>
<p>Inviter (User)</p>
<p><br />
</p>
<p><br />
</p></td>
<td><p>invitation.email, <a href="mailto:apertachasing@plos.org">apertachasing@plos.org</a> hardcoded bcc</p>
<p>Not editable</p></td>
<td><p>Aperta</p></td>
<td><p>paper_reviewer_task.rb#invitation_invited</p></td>
</tr>
<tr class="even">
<td><p> reviewer_accepted</p></td>
<td>Invitation</td>
<td><ul>
<li>1</li>
<li>2</li>
<li>3</li>
</ul></td>
<td>Maybe</td>
<td><p>It doesn't look like the task is used in the template – only as a way to get to the paper.</p>
<p>Also, we will need to expose the `token` field for InvitationContext</p>
<p>This is to the staff (or inviter).</p></td>
<td><p>Invitation</p>
<p>Inviter (as User)</p>
<p>InviteReviewerTask</p>
<p>Paper</p>
<p>Journal</p>
<p>Reviewer (as User)</p></td>
<td><p>inviter</p></td>
<td><p>Aperta</p></td>
<td><p>paper_reviewer_task.rb#invitation_accepted</p></td>
</tr>
<tr class="odd">
<td><p> reviewer_declined</p></td>
<td>Invitation</td>
<td><ul>
<li>1</li>
<li>2</li>
<li>3</li>
</ul></td>
<td>Maybe</td>
<td>This is mostly the same as the accepted case and probably the same context.</td>
<td><p>Invitation</p>
<p>Inviter/Assigner (as User)</p>
<p>Paper</p>
<p>Journal</p>
<p>Assignee/Reviewer (as User)</p></td>
<td><p>inviter</p></td>
<td><p>Aperta</p></td>
<td><p>paper_reviewer_task.rb#invitation_declined</p></td>
</tr>
<tr class="even">
<td><p>welcome_reviewer </p></td>
<td>ReviewerReport</td>
<td><ul>
<li>1</li>
<li>2</li>
<li>3</li>
</ul></td>
<td><br />
</td>
<td><br />
</td>
<td><p><br />
</p></td>
<td><p>invitee</p></td>
<td><p>Aperta</p></td>
<td><p>reviewer_report_task_creator.rb#find_or_create_related_task</p>
<p>calls reveiwer_mailer#welcome_reviewer</p></td>
</tr>
<tr class="odd">
<td>remind_before_due</td>
<td>Reviewer Report</td>
<td><ul>
<li>1</li>
<li>2</li>
<li>3</li>
</ul></td>
<td><div class="content-wrapper">
<p>APERTA-10712 - Create email templates for review reminder emails Closed</p>
</div></td>
<td><br />
</td>
<td>Reviewer Report</td>
<td>reviewer</td>
<td>Aperta</td>
<td>ReivewerMailer#remind_before_due</td>
</tr>
<tr class="even">
<td>first_late_notice</td>
<td>Reviewer Report</td>
<td><ul>
<li>1</li>
<li>2</li>
<li>3</li>
</ul></td>
<td><div class="content-wrapper">
<p>APERTA-10712 - Create email templates for review reminder emails Closed</p>
</div></td>
<td><br />
</td>
<td>Reviewer Report</td>
<td>reviewer</td>
<td>Aperta</td>
<td>ReivewerMailer#first_late_notice</td>
</tr>
<tr class="odd">
<td>second_late_notice</td>
<td>Reviewer Report</td>
<td><ul>
<li>1</li>
<li>2</li>
<li>3</li>
</ul></td>
<td><div class="content-wrapper">
<p>APERTA-10712 - Create email templates for review reminder emails Closed</p>
</div></td>
<td><br />
</td>
<td>Reviewer Report</td>
<td>reviewer</td>
<td>Aperta</td>
<td>ReivewerMailer#second_late_notice</td>
</tr>
<tr class="even">
<td>thank_reviewer</td>
<td>Reviewer Report</td>
<td><ul>
<li>1</li>
<li>2</li>
<li>3</li>
</ul></td>
<td><div class="content-wrapper">
<p>APERTA-11017 - Send an email to reviewers thanking them for the review Closed</p>
</div></td>
<td><br />
</td>
<td>Reviewer Report</td>
<td>reviewer</td>
<td>Aperta</td>
<td>ReviewerMailer#thank_reviewer</td>
</tr>
<tr class="odd">
<td><p><strong>register_decision_mailer.rb</strong></p>
<p>notify_author_email</p></td>
<td>Register Decision</td>
<td><ul>
<li>1</li>
<li>2</li>
<li>3</li>
</ul></td>
<td><div class="content-wrapper">
<p>APERTA-10380 - Convert email templates in &quot;Register Decision&quot; scenario Closed</p>
</div></td>
<td><p>The body of this one is stored in the database as a decision letter.</p>
<p>In the Register Decision task, an editor will choose a LetterTemplate associated with the RegisterDecisionScenario. The template is then rendered in the context of the paper and the rendered content is then edited in a TinyMCE editor.</p>
<p>One of these has already been converted to the Liquid syntax and these are already in the database.</p></td>
<td><p>Decision</p>
<p>Paper</p>
<p>Author (paper.creator)</p></td>
<td><p>paper.creator</p></td>
<td><p>Aperta</p></td>
<td><p>register_decision_task.rb#send_email</p></td>
</tr>
<tr class="even">
<td><p><strong>generic_mailer.rb</strong></p>
<p><strong><br />
</strong>send_email</p></td>
<td><br />
</td>
<td><ul>
<li>1</li>
<li>2</li>
<li>3</li>
</ul></td>
<td>Yes</td>
<td>Exceptions may need to have a wrapper. The other two elements here are simple strings</td>
<td><p>filename</p>
<p>Exception</p>
<p>ftp message</p></td>
<td><p>Staff admins</p></td>
<td>Aperta (billing_ftp, apex_service)
<p> </p></td>
<td><p>ftp_uploader_service.rb#notify_admin</p></td>
</tr>
<tr class="odd">
<td><p>send_email </p></td>
<td><br />
</td>
<td><ul>
<li>1</li>
<li>2</li>
<li>3</li>
</ul></td>
<td>No</td>
<td><p>This is the basic mailer for tasks</p>
<p>the :subject and :body params should have the template applied</p>
<p>:recipients may also need to run through the templater</p></td>
<td>(none)</td>
<td><p>All users listed in the task</p></td>
<td><p>Aperta(ad hoc task)</p></td>
<td><p>tasks_controller.rb#send_message</p></td>
</tr>
<tr class="even">
<td><p><strong>feedback_mailer.rb</strong></p>
<p><strong><br />
</strong>contact</p></td>
<td><br />
</td>
<td><ul>
<li>1</li>
<li>2</li>
<li>3</li>
</ul></td>
<td>Maybe</td>
<td>This mails feedback to a the staff. This likely does not need a template.</td>
<td><p>feedback (string)</p>
<p>subject?</p></td>
<td><p>ADMIN_EMAIL environment variable</p></td>
<td><p>user who filled feedback</p></td>
<td><p>feedback_controller.rb#create</p></td>
</tr>
<tr class="odd">
<td><p><strong>user_mailer.rb</strong></p>
<p><strong><br />
</strong>add_collaborator</p></td>
<td><br />
</td>
<td><ul>
<li>1</li>
<li>2</li>
<li>3</li>
</ul></td>
<td>Yes</td>
<td><p><br />
</p></td>
<td><p>Paper as manuscript</p>
<p>User (as invitee)</p>
<p>Journal</p>
<p><br />
</p></td>
<td><p>collaborator</p></td>
<td><p>logged in user</p></td>
<td><p>collaborations_controller.rb#create</p></td>
</tr>
<tr class="even">
<td><p>notify_staff_of_paper_withdrawal </p></td>
<td><br />
</td>
<td><ul>
<li>1</li>
<li>2</li>
<li>3</li>
</ul></td>
<td>Yes</td>
<td><p>Withdrawl needs a context with reason, withdrawn_by_user (as user or author)</p>
<p>The lists of editors and reviewers are pulled from paper. It may be nice to have these</p>
<p>available at the top-level of the template.</p></td>
<td><p>Paper as manuscript</p>
<p>Authors (corresponding authors)</p>
<p>Journal</p>
<p>Withdrawl (paper.latest_withdrawl)</p>
<p>HandlingEditors</p>
<p>CoverEditors</p>
<p>AcademicEditors</p>
<p>Reviewers</p></td>
<td><p>Email populated in `staff_email` for that journal</p></td>
<td><p>Aperta</p></td>
<td><p>papers_controller.rb#withdraw</p></td>
</tr>
<tr class="odd">
<td><p> mention_collaborator</p></td>
<td><br />
</td>
<td><ul>
<li>1</li>
<li>2</li>
<li>3</li>
</ul></td>
<td>Yes</td>
<td>(mention_collaborator view)</td>
<td><p>Comment</p>
<p>User (commenter and commentee)</p>
<p>Task</p>
<p>Paper</p>
<p>Journal</p></td>
<td><p>comentee</p></td>
<td><p>commenter</p></td>
<td><p>comment.rb#notify_mentioned_people</p></td>
</tr>
<tr class="even">
<td><p> add_participant</p></td>
<td><br />
</td>
<td><ul>
<li>1</li>
<li>2</li>
<li>3</li>
</ul></td>
<td>Yes</td>
<td><p>(add_participant view)</p></td>
<td><p>Task</p>
<p>Paper</p>
<p>Journal</p>
<p>User (assignee and assigner)</p></td>
<td><p>assignee</p></td>
<td><p>assigner</p></td>
<td><p>task.rb#notify_new_participant,</p>
<p>participation_factory.rb#send_notification</p></td>
</tr>
<tr class="odd">
<td><p>notify_added_to_topic </p></td>
<td><br />
</td>
<td><ul>
<li>1</li>
<li>2</li>
<li>3</li>
</ul></td>
<td>Yes</td>
<td>(notify_added_to_topic view)</td>
<td><p>Paper</p>
<p>User (invitor, invitee)</p>
<p>DiscussionTopic</p></td>
<td><p>participant</p></td>
<td><p>Aperta</p></td>
<td><p>subscribers/../email_new_participant.rb#call</p></td>
</tr>
<tr class="even">
<td><p> notify_mention_in_discussion</p></td>
<td><br />
</td>
<td><ul>
<li>1</li>
<li>2</li>
<li>3</li>
</ul></td>
<td>Yes</td>
<td>(notify_mention_in_discussion_view)</td>
<td><p>Paper</p>
<p>User</p>
<p>DiscussionTopic</p>
<p>DiscussionReply</p></td>
<td><p>mentionee</p></td>
<td><p>Aperta</p></td>
<td><p>subscribers/../email_people_mentioned.rb#call</p></td>
</tr>
<tr class="odd">
<td><p>notify_creator_of_revision_submission</p>
<p>notify_creator_of_check_submission</p>
<p>notify_creator_of_initial_submission</p>
<p>notify_creator_of_paper_submission</p></td>
<td><br />
</td>
<td><ul>
<li>1</li>
<li>2</li>
<li>3</li>
</ul></td>
<td>Yes</td>
<td><p>There are four different notifications here that follow the same &quot;shape&quot; and have the same data.</p>
<p>Only the submission state differs and is captured in the table above</p></td>
<td><p>Paper</p>
<p>User (as author)</p>
<p>Journal</p></td>
<td><p>author</p></td>
<td><p>Aperta</p></td>
<td><p>subscribers/../email_creator.rb#call</p></td>
</tr>
<tr class="even">
<td><p> add_editor_to_editors_discussion</p></td>
<td><br />
</td>
<td><ul>
<li>1</li>
<li>2</li>
<li>3</li>
</ul></td>
<td>Yes</td>
<td>Oddly, there is no discussion topic here. It is invited editors to the discussion, but only at the task level.</td>
<td><p>Task</p>
<p>User (as invitee)</p>
<p>Paper</p></td>
<td><p>invitee (editor)</p></td>
<td><p>Aperta</p></td>
<td><p>editors_discussion_task.rb#notify_new_participant</p></td>
</tr>
<tr class="odd">
<td>notify_coauthor_of_paper_submission</td>
<td><br />
</td>
<td><ul>
<li>1</li>
<li>2</li>
<li>3</li>
</ul></td>
<td>Yes</td>
<td><p>These emails are sent to each coauthor, so that record is brought to the top.</p>
<p>There is also a recommendations_url in the view for this one.</p></td>
<td><p>Paper</p>
<p>Journal</p>
<p>Coauthor (From author list)</p>
<p>Authors (user list)</p></td>
<td>coauthor</td>
<td>Aperta</td>
<td>subscribers/../email_coauthors.rb#call</td>
</tr>
<tr class="even">
<td><p><strong>billing_salesforce_mailer.rb</strong></p>
<p>notify_site_admins_of_syncing_error</p></td>
<td><br />
</td>
<td><ul>
<li>1</li>
<li>2</li>
<li>3</li>
</ul></td>
<td>Maybe</td>
<td><p>This relies on a message passed in</p>
<p>There are two cases, but these get filled in with code variables.</p>
<p>I don't think this requires a template.</p></td>
<td><p>Paper</p>
<p>Admin Emails</p>
<p>message</p></td>
<td><p>journal_admin_emails (paper.journal.admins)&lt;–may change after old roles ripped out</p></td>
<td><p>Aperta</p></td>
<td><p>salesforce_manuscript_update_worker.rb#email_admin_error</p></td>
</tr>
<tr class="odd">
<td><p><strong>initial_decision_mailer.rb</strong></p>
<p>notify</p></td>
<td><br />
</td>
<td><ul>
<li>1</li>
<li>2</li>
<li>3</li>
</ul></td>
<td>Yes</td>
<td>This will be similar to the register decision method. Or maybe the same?</td>
<td><p>Decision</p>
<p>Paper</p>
<p>Creator (as Author)</p></td>
<td><p>paper creator</p></td>
<td><p>Aperta</p></td>
<td><p>initial_decision_task.rb#send_email</p></td>
</tr>
<tr class="even">
<td><p><strong>paper_editor_mailer.rb</strong></p>
<p>notify_invited</p></td>
<td>InvitationScenario</td>
<td><ul>
<li>1</li>
<li>2</li>
<li>3</li>
</ul></td>
<td>Yes</td>
<td>Mailer uses invitation.body</td>
<td><p>Invitation</p>
<p>Invitee (User)</p>
<p>Paper</p>
<p>Journal</p>
<p>Task</p></td>
<td><p>invitation.email, <a href="mailto:apertachasing@plos.org">apertachasing@plos.org</a> hardcoded bcc'ed</p></td>
<td><p>Aperta</p></td>
<td><p>paper_editor_task.rb#invitation_invited</p></td>
</tr>
<tr class="odd">
<td><p><strong>changes_for_author_mailer.rb</strong></p>
<p>notify_changes_for_author<strong><br />
</strong></p></td>
<td><br />
</td>
<td><ul>
<li>1</li>
<li>2</li>
<li>3</li>
</ul></td>
<td>Yes</td>
<td>This could be an interesting one. There is the overall template text that could be converted. There is also a section that inserts a `task.letter` portion. That may require an independent template.</td>
<td><p>Author</p>
<p>Task</p>
<p>Paper</p>
<p>Journal</p></td>
<td><p>paper.creator</p></td>
<td><p>Aperta</p></td>
<td><p>changes_for_author_task.rb#notify_changes_for_author</p></td>
</tr>
<tr class="even">
<td><p> notify_changes_for_author</p></td>
<td><p><br />
</p></td>
<td><ul>
<li>1</li>
<li>2</li>
<li>3</li>
</ul></td>
<td>Yes</td>
<td>This could be an interesting one. There is the overall template text that could be converted. There is also a section that inserts a `task.letter` portion. That may require an independent template.</td>
<td><p>Author</p>
<p>Task</p>
<p>Paper</p>
<p>Journal</p></td>
<td><p>paper.admins</p></td>
<td><p>Aperta</p></td>
<td><p>notify_author_of_changes_needed_service.rb#notify_tech_fixed</p></td>
</tr>
</tbody>
</table>

Current Scenarios and Merge Fields (as of 1/10/2018)

<table>
<thead>
<tr class="header">
<th><p>Manuscript,</p>
<p>Preprint Decision</p></th>
<th>Reviewer Report</th>
<th><p>Invitation,</p>
<p>Paper Reviewer</p></th>
<th>Decision</th>
<th>Tech Check</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><p>journal<br />
__logo_url<br />
__name<br />
__staff_email<br />
manuscript<br />
__abstract<br />
__academic_editors[]<br />
____email<br />
____first_name<br />
____full_name<br />
____last_name<br />
__authors[]<br />
____affiliation<br />
____author_initial<br />
____email<br />
____first_name<br />
____last_name<br />
__corresponding_authors[]<br />
____affiliation<br />
____author_initial<br />
____email<br />
____first_name<br />
____last_name<br />
__creator<br />
____email<br />
____first_name<br />
____full_name<br />
____last_name<br />
__editor<br />
____email<br />
____first_name<br />
____full_name<br />
____last_name<br />
__handling_editors[]<br />
____email<br />
____first_name<br />
____full_name<br />
____last_name<br />
__paper_type<br />
__title<br />
__url</p></td>
<td><p>journal<br />
__logo_url<br />
__name<br />
__staff_email<br />
manuscript<br />
__abstract<br />
__academic_editors[]<br />
____email<br />
____first_name<br />
____full_name<br />
____last_name<br />
__authors[]<br />
____affiliation<br />
____author_initial<br />
____email<br />
____first_name<br />
____last_name<br />
__corresponding_authors[]<br />
____affiliation<br />
____author_initial<br />
____email<br />
____first_name<br />
____last_name<br />
__creator<br />
____email<br />
____first_name<br />
____full_name<br />
____last_name<br />
__editor<br />
____email<br />
____first_name<br />
____full_name<br />
____last_name<br />
__handling_editors[]<br />
____email<br />
____first_name<br />
____full_name<br />
____last_name<br />
__paper_type<br />
__title<br />
__url<br />
review<br />
__answers[]<br />
____ident<br />
____question<br />
____string_value<br />
____value<br />
____value_type<br />
__datetime<br />
__due_at<br />
__due_at_with_minutes<br />
__invitation_accepted?<br />
__rendered_answer_idents<br />
__rendered_answers<br />
__reviewer<br />
____email<br />
____first_name<br />
____full_name<br />
____last_name<br />
__reviewer_name<br />
__reviewer_number<br />
__revision<br />
__state<br />
__status<br />
reviewer<br />
__email<br />
__first_name<br />
__full_name<br />
__last_name</p></td>
<td><p>invitation<br />
__decline_reason<br />
__due_in_days<br />
__reviewer_suggestions<br />
__state<br />
invitee<br />
__email<br />
__first_name<br />
__full_name<br />
__last_name<br />
invitee_name_or_email<br />
inviter<br />
__email<br />
__first_name<br />
__full_name<br />
__last_name<br />
journal<br />
__logo_url<br />
__name<br />
__staff_email<br />
manuscript<br />
__abstract<br />
__academic_editors[]<br />
____email<br />
____first_name<br />
____full_name<br />
____last_name<br />
__authors[]<br />
____affiliation<br />
____author_initial<br />
____email<br />
____first_name<br />
____last_name<br />
__corresponding_authors[]<br />
____affiliation<br />
____author_initial<br />
____email<br />
____first_name<br />
____last_name<br />
__creator<br />
____email<br />
____first_name<br />
____full_name<br />
____last_name<br />
__editor<br />
____email<br />
____first_name<br />
____full_name<br />
____last_name<br />
__handling_editors[]<br />
____email<br />
____first_name<br />
____full_name<br />
____last_name<br />
__paper_type<br />
__title<br />
__url</p></td>
<td><p>journal<br />
__logo_url<br />
__name<br />
__staff_email<br />
manuscript<br />
__abstract<br />
__academic_editors[]<br />
____email<br />
____first_name<br />
____full_name<br />
____last_name<br />
__authors[]<br />
____affiliation<br />
____author_initial<br />
____email<br />
____first_name<br />
____last_name<br />
__corresponding_authors[]<br />
____affiliation<br />
____author_initial<br />
____email<br />
____first_name<br />
____last_name<br />
__creator<br />
____email<br />
____first_name<br />
____full_name<br />
____last_name<br />
__editor<br />
____email<br />
____first_name<br />
____full_name<br />
____last_name<br />
__handling_editors[]<br />
____email<br />
____first_name<br />
____full_name<br />
____last_name<br />
__paper_type<br />
__title<br />
__url<br />
reviews[]<br />
__answers[]<br />
____ident<br />
____question<br />
____string_value<br />
____value<br />
____value_type<br />
__datetime<br />
__due_at<br />
__due_at_with_minutes<br />
__invitation_accepted?<br />
__rendered_answer_idents<br />
__rendered_answers<br />
__reviewer<br />
____email<br />
____first_name<br />
____full_name<br />
____last_name<br />
__reviewer_name<br />
__reviewer_number<br />
__revision<br />
__state<br />
__status</p></td>
<td><p>author<br />
__email<br />
__first_name<br />
__full_name<br />
__last_name<br />
footer<br />
intro<br />
journal<br />
__logo_url<br />
__name<br />
__staff_email<br />
manuscript<br />
__abstract<br />
__academic_editors[]<br />
____email<br />
____first_name<br />
____full_name<br />
____last_name<br />
__authors[]<br />
____affiliation<br />
____author_initial<br />
____email<br />
____first_name<br />
____last_name<br />
__corresponding_authors[]<br />
____affiliation<br />
____author_initial<br />
____email<br />
____first_name<br />
____last_name<br />
__creator<br />
____email<br />
____first_name<br />
____full_name<br />
____last_name<br />
__editor<br />
____email<br />
____first_name<br />
____full_name<br />
____last_name<br />
__handling_editors[]<br />
____email<br />
____first_name<br />
____full_name<br />
____last_name<br />
__paper_type<br />
__title<br />
__url<br />
paperwide_sendback_reasons<br />
sendback_reasons[]<br />
__ident<br />
__question<br />
__string_value<br />
__value<br />
__value_type</p></td>
</tr>
</tbody>
</table>

**Note: **Newly-created merge fields need to be added to the file
tahi/config/letter\_templates/dummy\_data.yml ( APERTA-9390 - User can
preview template with dummy data Closed )
