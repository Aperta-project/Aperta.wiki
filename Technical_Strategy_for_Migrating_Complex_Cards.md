# Technical Strategy for Migrating 'Complex' Cards

(See APERTA-10579 for background)

-   What is the difference between a complex card and a simple card?
-   How do I build the server side implementation?
-   How do I build the client side implementation?

### What is a 'Complex' Card? 

In short, a complex card is one that has special functionality in the
Aperta back end. Remember that a 'Card' is represented as an instance of
a 'Task' subclass in the database.

Some examples of 'special functionality':

-   The serializers for different Task subclasses (especially for
    snapshots and typesetting) will have special behavior.  For example,
    TahiStandardTasks::FigureTask doesn't have any custom logic but
    Snapshot::FigureTaskSerializer does.
-   Some of our Task subclasses have special methods or logic defined on
    them, for instance TahiStandardTasks::RegisterDecisionTask.
     Normally this logic is called by a controller, or by an associated
    model like an Invitation
-   Some Task subclasses are used by the system as a way to add new
    cards to the paper after a certain point in the paper lifecycle,
    like in the PlosBioTechCheck::NotifyAuthorOfChangesNeededService
    where it creates a ChangesForAuthorTask.
-   Some Task subclasses act as owners for other kinds of models, for
    instance TahiStandardTasks::ReviewerReportTask has\_many reviewer
    reports

### How should complex cards be implemented on the server?

For the time being, I recommend the following:

1.  We should **start by using the existing Task subclasses** we have in
    place to represent the behavior of certain types of Cards.  Given
    our current time constraints it doesn't seem pragmatic to support
    arbitrary combinations of logic with our existing Task classes, nor
    to try to rework them entirely without having more informed use
    cases for those combinations. For instance, we currently have a card
    that lets users invite an editor to a paper. On the back end we use
    the TahiStandardTasks:PaperEditorTask class to hold the callbacks
    and the logic associated with actually creating those invitations.
     The cards that we migrate in the near future will likely contain
    content that is very similar to existing cards, and also very
    similar functionality.  If admins can associate a Task type to a
    given card via the UI, they can essentially assign some predefined
    back end behavior to that card.  
2.  As we migrate Cards that are currently associated with Task
    subclasses, we should ask ourselves if we can fold the functionality
    of that Task Subclass into the CustomCardTask and
    CustomCardTaskSerializer.  For instance, the FigureTask has no
    special logic, and the FigureTaskSerializer simply descends from the
    TaskSerializer.  Only the Snapshot::FigureTaskSerializer is
    different - it serializes figures from the paper.  We might be able
    to make the figure snapshot logic switch on something else, like
    whether a certain type of CardContent is present in the card.  
      

### How should complex cards be implemented on the client?

Complex cards really entail special server behavior, not client
behavior.  For special front end functionality, we should create new
pieces of CardContent that encapsulate that behavior. It's likely that
the client implementations for cards with server-driven behavior will be
indistinguishable from simpler cards.  

### Migrating and Customizing Complex Cards

-   The user-facing content of complex cards will be customized in
    exactly the same fashion as that of simpler cards: CardContent
    created via the xml editor.  Specifying the 'Card Type' (the Task
    subclass) of a given card in the editor won't imbue that card with
    any sort of hidden content or template on the front end.  Admins
    will still have to fill out the Card in its entirety. 
-   In order to migrate complicated front end behavior to card config,
    the most pragmatic approach will be to try to **reuse existing
    Aperta components (adapting or wrapping them for use in card config)
    wherever possible. **That way we can also leverage the existing
    styles of those components if we want to.  As a general example,
    invitations are all rendered by an `invitation-manager` component.
     We could wrap that existing component in a
    new `card-content/invitation-list` component.  `invitation-manager`
    pulls invitations out of the task that's passed to it, and if the
    card type has been set correctly, we'll also be able to pass
    invitations into our card content.  

Here's a very general flow for the process to convert an existing card.

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<tbody>
<tr class="odd">
<td><table>
<caption> </caption>
<tbody>
<tr class="odd">
<td><img src="attachments/49972598/49973036.png" class="gliffy-macro-image" /></td>
</tr>
</tbody>
</table></td>
</tr>
</tbody>
</table>

### Case Study 1: 'Upload Manuscript' Card (APERTA-10397)

The Upload Manuscript card 

On the backend the `UploadManuscriptTask` contains some custom logic
that's invoked by the `RegisterDecisionTask` after a decision is
registered.  

``` ruby
module TahiStandardTasks
  # :nodoc:
  class UploadManuscriptTask < ::Task
    include ::MetadataTask

    DEFAULT_TITLE = 'Upload Manuscript'.freeze
    DEFAULT_ROLE_HINT = 'author'.freeze
    def active_model_serializer
      TaskSerializer
    end

    def self.setup_new_revision(paper, phase)
      existing_uploading_manuscript_task = find_by(paper: paper)
      if existing_uploading_manuscript_task
        existing_uploading_manuscript_task
          .update(completed: false, phase: phase)
      else
        TaskFactory.create(self, paper: paper, phase: phase)
      end
    end
  end
end

```

Moving this logic out of the task itself is beyond the scope of this
conversion, but it's useful to know what's there before getting started.

  

On the front end, the existing Card allows users to upload a file that
will serve as the new paper. 

Here's the template for this card:

``` xml
{{partial "task-completed-section"}}

<div class="task-main-content">
  {{#if taskStateToggleable}}
    {{#if pdfAllowed}}
      <p>
        You may upload a manuscript in either Microsoft Word (.docx or .doc) or PDF format. You can upload a replacement manuscript file at any time before you submit.
      </p>
      <p>
        <b>Microsoft Word format:</b> Manuscripts uploaded in this format can take advantage of automatic
        inline figure placement and visual version comparison features.
      </p>
      <p>
        <b>PDF format:</b> For authors uploading a PDF manuscript file, figures and any SI information
        can be included in the manuscript and are not required separately for initial assessment.
        If a revision is invited, separate figure and SI file upload will be required.
        If preferred, you may upload those files separately before completing your submission.
      </p>
    {{else}}
     You can upload a replacement manuscript file at any time before you
     submit.
    {{/if}}
      <div>
    {{#if manuscriptUploaded}}
        <a href="{{s3Url}}"
           class="download-docx"
           title="{{filename}}">
           {{fa-icon fileTypeClass}} {{filename}}
        </a>
    {{else}}
      <a href={{paper-download-link paper=task.paper}}
         target="_new">
         {{fa-icon fileTypeClass}} {{task.paper.file.filename}}
      </a>
    {{/if}}
      <span class="fileinput-button manuscript-task">
        {{fa-icon icon="refresh"}}
        <span>Replace</span>
        {{file-uploader id="upload-files"
                        railsMethod="PUT"
                        accept=(if pdfAllowed ".docx,.doc,.pdf" ".docx,.doc")
                        start="uploadStarted"
                        progress="uploadProgress"
                        done="uploadFinished"
                        addingFileFailed="fileAddError"
                        error="uploadError"
                        filePrefix="paper/manuscript"
                        url=manuscriptUploadUrl
                        disabled=isNotEditable}}
      </span>
      </div>
  {{else}}
    <p>You are unable to upload a new manuscript while your submission is under review.</p>
  {{/if}}

  {{#if uploadError}}
    <p>We're sorry, '{{fileName}}' is not a valid file type.</p>
    {{#if pdfAllowed}}
      <p>Please upload a Microsoft Word file (.docx or .doc) or PDF.</p>
    {{else}}
      <p>Please upload a Microsoft Word file (.docx or .doc).</p>
    {{/if}}
  {{/if}}

  {{#if isUploading}}
    <div id="paper-manuscript-upload">
      {{#if showProgress}}
        <div class="progress">
          <div class="progress-bar" style={{progressBarStyle}}></div>
        </div>
      {{/if}}
    </div>
  {{/if}}

  {{#if needsSourcefile}}
    {{upload-source-file task=task message=validationErrors.hasSourceIfNeeded}}
  {{/if}}

</div>

```

Already there are some top-level bindings
here `pdfAllowed`, `manuscriptUploadUrl`, etc as well as the actions.
 I'll deal with those after chunking up the template.

### Step 1: Replace the file uploader with `card-content/file-uploader`

The uploader itself is the biggest chunk of the card, I'll do that
first.  Here's that section specifically:

``` java
    {{#if manuscriptUploaded}}
        <a href="{{s3Url}}"
           class="download-docx"
           title="{{filename}}">
           {{fa-icon fileTypeClass}} {{filename}}
        </a>
    {{else}}
      <a href={{paper-download-link paper=task.paper}}
         target="_new">
         {{fa-icon fileTypeClass}} {{task.paper.file.filename}}
      </a>
    {{/if}}
      <span class="fileinput-button manuscript-task">
        {{fa-icon icon="refresh"}}
        <span>Replace</span>
        {{file-uploader id="upload-files"
                        railsMethod="PUT"
                        accept=(if pdfAllowed ".docx,.doc,.pdf" ".docx,.doc")
                        start="uploadStarted"
                        progress="uploadProgress"
                        done="uploadFinished"
                        addingFileFailed="fileAddError"
                        error="uploadError"
                        filePrefix="paper/manuscript"
                        url=manuscriptUploadUrl
                        disabled=isNotEditable}}
      </span>
      </div>
  {{else}}
    <p>You are unable to upload a new manuscript while your submission is under review.</p>
  {{/if}}

  {{#if uploadError}}
    <p>We're sorry, '{{fileName}}' is not a valid file type.</p>
    {{#if pdfAllowed}}
      <p>Please upload a Microsoft Word file (.docx or .doc) or PDF.</p>
    {{else}}
      <p>Please upload a Microsoft Word file (.docx or .doc).</p>
    {{/if}}
  {{/if}}

  {{#if isUploading}}
    <div id="paper-manuscript-upload">
      {{#if showProgress}}
        <div class="progress">
          <div class="progress-bar" style={{progressBarStyle}}></div>
        </div>
      {{/if}}
    </div>
  {{/if}}
```

The uploader describe here behaves very similarly to an existing
component in Aperta: the `attachment-manager`

-   Allows the user to upload a file, which will then be posted to a
    specific path in the rails backend
-   Displays errors for the upload, with specific text.
-   shows a progress bar for the upload
-   allows users to replace an existing upload

For reference here's the attachment manager template. All the major
parts are there.  This component is currently used
by `card-content/file-uploader`, so we already have it wrapped for card
config.

``` java
{{#if showDescription}}
  <p class="description">
    {{#unless (and disabled (not preview))}}
      {{{description}}}
    {{/unless}}
  </p>
{{/if}}

{{#each attachments as |attachment|}}
  {{#if attachment.readyIssuesArray.length}}
    {{card-content/validation-errors errors=attachment.readyIssuesArray}}
  {{/if}}

  {{attachment-item accept=accept
                    attachment=attachment
                    disabled=disabled
                    filePath=filePath
                    hasCaption=hasCaption
                    caption=attachment.caption
                    captionChanged=attrs.captionChanged
                    cancelUpload=attrs.cancelUpload
                    deleteFile=attrs.deleteFile
                    noteChanged=attrs.noteChanged
                    uploadFinished=attrs.updateAttachment}}
{{/each}}

{{#each fileUploads as |f|}}
  {{upload-preview upload=f}}
{{/each}}

<div>
  {{error-message message=uploadErrorMessage displayIcon=true}}
</div>

{{#if showAddButton}}
  <div class="button-secondary button--green fileinput-button {{if disableAddButton "button--disabled"}}">
    {{buttonText}}
    <div class="{{if uploadInProgress "hidden"}}">
      {{file-uploader class="add-new-attachment"
                         accept=accept
                         filePrefix=filePath
                         multiple=multiple
                         disabled=disableAddButton
                         addingFileFailed=(action "uploadError")
                         progress=(action "uploadProgress")
                         done=(action "uploadFinished")
                         start=(action "fileAdded")}}
    </div>
  </div>
{{/if}}

```

There are, however, a few places where this existing component would
need to be further customized.  APERTA-10397 lists some goals for
configurability for this new custom card:

1.  Explainer text used when an upload is a valid option (i.e. before
    submit) 
2.  Explainer text used when an upload is not a valid option (i.e. after
    submit)
3.  Explainer text used when a source file is required
4.  Error message used when wrong file type is specified 
5.  The prompt used for uploading a new file
6.  The file extension(s) considered valid for the primary manuscript
7.  The file extension(s) considered valid for source file(s)

  

After looking at that list and examining the existing attachment manager
implementation there are a few key gaps to bridge:

-   To use the attachment manager here, it needs to support custom error
    messages in the case of invalid file types - currently they're
    hardcoded.
-   If I use the card-config/file-uploader component that exists, the
    path for the uploaded file is currently hardcoded and it'll need to
    be parameterized.
-   The layout for file uploads and error messages are different between
    the existing card and the common file uploader I'd like to use.
     I'll have to check with UX and product to make sure that the common
    component I want to use will still be acceptable, otherwise all bets
    are off.

If all that works out, my template will look something like:

``` java
{{partial "task-completed-section"}}

<div class="task-main-content">
  {{#if taskStateToggleable}}
    {{#if pdfAllowed}}
      <p>
        You may upload a manuscript in either Microsoft Word (.docx or .doc) or PDF format. You can upload a replacement manuscript file at any time before you submit.
      </p>
      <p>
        <b>Microsoft Word format:</b> Manuscripts uploaded in this format can take advantage of automatic
        inline figure placement and visual version comparison features.
      </p>
      <p>
        <b>PDF format:</b> For authors uploading a PDF manuscript file, figures and any SI information
        can be included in the manuscript and are not required separately for initial assessment.
        If a revision is invited, separate figure and SI file upload will be required.
        If preferred, you may upload those files separately before completing your submission.
      </p>
    {{else}}
     You can upload a replacement manuscript file at any time before you
     submit.
    {{/if}}
      <div>
    {{card-content/file-uploader}} <!-- this will be a modified file-uploader that allows for a custom upload path and custom error messages --!>

  {{#if needsSourcefile}}
    {{upload-source-file task=task message=validationErrors.hasSourceIfNeeded}}
  {{/if}}

</div>
```

### Step 2: Converting upload-source-file

The existing `upload-source-file` component is also fairly similar
to `card-content/file-uploader`.  I'll assume that I can use the same
thing here.

### Step 3: Mixing configurable text with 'if' blocks

The most complicated part of converting this card is going to be the
mixture of logic (provided by us, the devs) and content (provided by our
users via the xml).

Here's what the template looks like with the configurable text squashed
together.  We'll need to conditionally display some user-configured
text.  

``` java
{{partial "task-completed-section"}} <!-- this is common to every task, so I can ignore it for the purposes of this discussion -->

<div class="task-main-content">
  {{#if taskStateToggleable}} <!-- taskStateToggleable is an alias for 'isEditableDueToPermissions'.
    {{#if pdfAllowed}}
      <!-- configurable text -->
    {{else}}
     <!-- configurable text -->
    {{/if}}
      <div>
    {{card-content/file-uploader}} <!-- this will be a modified file-uploader that allows for a custom upload path and custom error messages -->

  {{#if needsSourcefile}}
    {{card-content/file-uploader}} <!-- replace the previous custom uploader with the common one -->
  {{/if}}
</div>
```

I'll look at the first `if` as an example:

``` java
{{#if pdfAllowed}}
      <!-- configurable text -->
    {{else}}
     <!-- configurable text -->
{{/if}}
```

  

At this point I think there are two general choices:

1.  Allow the user to provide content for 'pdfAllowed' - both the true
    and false branches, and manually render that content.
2.  Expose some kind of `<card-content content-type="if">` to the user.

For me \#2 wins hands down.  I'll have to work out many of the details
(what values do we expose, is it safe, etc) but for the time being this
will solve most of my current and future problems.

**Choosing how to parameterize semi-custom components will likely be the
hardest part of converting existing cards, and of creating new ones.**

If I create an 'if' component, here's an example of how it might be used
in the xml editor.  We developers expose the values and make it work,
and the users decide where to use it.

``` java
<card-content content-type="if" key="pdfAllowed">
  <card-content content-type="text">
    <text>Text if true<text>
  </card-content>
 <card-content content-type="text">
    <text>Text if false<text>
  </card-content>
</card-content>
```

  

  

## Attachments:

![](images/icons/bullet_blue.gif){width="8" height="8"} [Screen Shot
2017-07-31 at 2.21.22 PM.png](attachments/49972598/49972886.png)
(image/png)  
![](images/icons/bullet_blue.gif){width="8" height="8"} [converting
existing templates](attachments/49972598/49973037)
(application/gliffy+json)  
![](images/icons/bullet_blue.gif){width="8" height="8"} [converting
existing templates.png](attachments/49972598/49973038.png) (image/png)  
![](images/icons/bullet_blue.gif){width="8" height="8"} [converting
existing templates](attachments/49972598/49973035)
(application/gliffy+json)  
![](images/icons/bullet_blue.gif){width="8" height="8"} [converting
existing templates.png](attachments/49972598/49973036.png) (image/png)  
