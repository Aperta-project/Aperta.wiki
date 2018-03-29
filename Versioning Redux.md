# Versioning Redux

On 10 Apr 2017 Unknown User (cwestra), Unknown User (mdoel), Unknown
User (saghajani), Ramzi Chair, Shane Cyr and Jeffrey Gray met to discuss
issues we have had with the concept of versioning in Aperta. This page
will capture the action items, and initiatives coming out of this
meeting. The hope is this page will branch out into finer grained
efforts/descriptions. Please correct any misrepresentations if you were
one of the attendees

  

## Defining a domain specific language around concepts

-   ***Version*** is the common and best choice as a definite reference,
    e.g. "Version 0". It refers to a manuscript, as well as to the
    manuscript and associated files and metadata as a whole. The
    boundaries for a version are its inception and its decision, where
    inception is defined as initial creation of the manuscript or
    record, or edits to the manuscript or record that follow a decision.
-   ***Revision*** is either the act or period of revising, or a
    non-zero version. It's best to use this as an indefinite reference,
    or to refer to the most recent version, but to avoid confusion about
    zero- vs. one-indexed counting, the preferred term for calling out a
    specific version should be "Version 2".
-   ***Full version*** and ***point version*** should be favored over
    "major" and "minor", as those terms collide with terms for types of
    revise decision.
-   ***Rounds*** is not a commonly used word. Aperta used to use it
    around reviews, which because it was not the same as "version" or
    "revision", suggested rounds of reviews could happen independent of
    versions. They don't.

## Figure out product demands around versioning/support

The way we handle versioning from a product perspective is largely
correct at this point, though a continued move toward history in
addition to diffing will help clarify what a specific version's metadata
looked like; in some cases a history just provides a less cluttered view
and in other cases diffing just doesn't make a lot of sense (think Cover
Letter).

Similarly, our approach to what content gets versioned has improved and
is coming in line with expectations. Essentially, all versions, full and
point, should have all related manuscript metadata, card data, files,
and reviews stored with a relationship to that version, and should
persist indefinitely with some exceptions which also persist
indefinitely but are not related exclusively to a version:

-   Manuscript-level role assignments, including reviewers (as distinct
    from their version-specific review reports, which do get versioned)
-   Discussions
-   Correspondence
-   Recent Activity

Full and point versions should be applied according to what is shown in
this diagram (and I believe they are, with the exception of the
production step that can be addressed with planned work to support
that):

![](attachments/46498565/46499271.png){height="250"}

The main gap not accounted for in the way we do versioning right now is
that snapshots are taken at submission, but after submission, staff can
still edit metadata. These metadata changes are then not accounted for
in diffing, which compares snapshots. Use cases where this becomes
problematic include staff adjustments to metadata for a manuscript in
flight, and during production.

It seems like what we need to consider here is a two-part adjustment: 1)
switch snapshotting (back?) to happen at decision, the point at which
"current version" becomes "previous version" and a new potential version
is essentially born; and 2) until that snapshot is taken, when the most
recent version is part of the comparison, make version comparison use
"current version," rather than the most recent snapshot. Current version
would need to mean everything that is currently true about the
manuscript record — that is, if we imagine comparison continues to use a
current version "snapshot", that snapshot would need to be updated with
any and every change to the record. 

## Gathering Developer Anecdotes around problems we have had managing versioning

### Break out by type with examples

#### Papers

-   We often confuse *latest* and *draft* Decisions or VersionedTexts.
    We've had a few hotfix-causing bugs where we incorrectly used the
    wrong one. Example
    bug: [APERTA-9794](https://jira.plos.org/jira/browse/APERTA-9794) (by Jack
    LaBarba)

#### Attachments

-   I needed to find the last manuscript file associated with each
    VersionedText on a paper, but it was very hard. We had the past
    versions in papertrail records, but I had to match them up to
    VersionedTexts through time stamps which was error-prone and
    difficult. (by Jack LaBarba)
-   I needed to reconstruct the historical version of attachment files
    for each VersionedText on a paper so I could render them in a
    template. We keep historical data in snapshots, but reifying that
    data into models which could be used in a template was
    difficult. *(by Jack LaBarba)*
-   Attachment snapshots (which we use for versioning purposes for
    attachments well) is a big pain.  The 'content' is stored as a
    JSONB, which is both tricky to query against and to run migrations
    against.   (by Michael Walsh)
-   We denormalize ManuscriptAttachment s3 file information onto
    VersionedText so we can keep track of the latest files associated
    with each versioned text. This makes our code harder to read and it
    is a possible source of bugs if it gets out of sync. (by Jack
    LaBarba)
-   Our mapping from database data to s3 files is unclear. Some of our
    records use carrierwave to form a very clear association between s3
    and a database record, but we have other database tables which
    reference s3 files where the linkage (ie referential integrity)
    isn't so clean. It's also confusing to have many different ways to
    manage s3 files. (by Jack LaBarba)
    -   This is been a pain for me as well.  It would be great if we can
        have be entirely handled by CarrierWave and the S3 fog provider
        if we can. (by Michael Walsh)

#### ResourceProxy

-   Once we had a bunch of broken links to s3 files in snapshotted data.
    It turns out we were incorrectly deleting resource tokens to files
    which we still needed. Out of fear, we determined that it was unsafe
    to delete resource tokens at all. (by Jack LaBarba)
-   It's unclear what the role of ResourceTokens are anymore. They
    provide a permanent, unauthenticated access to secure files which
    seems tantamount to just making our s3 bucket public. This seems
    like it might violate the original intent of the model and is a
    possible security concern. (by Jack LaBarba)
    -   I agree to an extent, but I don't know how we would be able to
        have people see S3 assets otherwise when emails are sent out
        (which I think is the primary use case).  If we just embed them
        at send time, we just run into the size limit issue again. (by
        Michael Walsh)

...

## High Level Versioning Problems

1.  Define more points of snapshotting in the workflow Shane Cyr

2.  Separating user-facing versions from internal versions 
3.  Inconsistency in version tracking for different asset attachment
4.  Replace snapshots or make them easier to use

## Related Epics

<https://jira.plos.org/jira/browse/APERTA-9222>

<https://jira.plos.org/jira/browse/APERTA-9756>

## What data and code models are we currently/Posting a graphical representation of our schema as it exists today with foreign keys

This schema diagram only contains the core tables, not all. This is our
schema as of 4/17/2017. I have placed tables related to each other close
together. I also have the original schema with everything in it if
needed.

![](attachments/46498565/46499001.jpg){height="250"}

...

## Attachments

  

...

  

  

Other notes:

Categories

-   Paper lifecycle
-   metadata about manuscript
-   Attachments

  

## Attachments:

![](images/icons/bullet_blue.gif){width="8" height="8"}
[Tahi\_core\_schema.jpg](attachments/46498565/46499001.jpg)
(image/jpeg)  
![](images/icons/bullet_blue.gif){width="8" height="8"} [Versioning
phases.png](attachments/46498565/46499271.png) (image/png)  
![](images/icons/bullet_blue.gif){width="8" height="8"} [Versioning
phases.png](attachments/46498565/46499271.png) (image/png)  

