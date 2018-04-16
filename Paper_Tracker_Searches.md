# Paper Tracker Searches

# Saved Searches

These searches are pre-loaded in Aperta and can be found on the
right-hand side when in the Paper Tracker area. Also see this [Google
Doc](https://docs.google.com/document/d/1_CnGn1c6fwZTRVqpaHtJZ7G5riR_AVWbxSu_h9AJQsc/edit)of
Saved Searches.**  
**

NOTE: Any search that states “per editor” in the title here uses the
“USER me” functionality, so the PAs will need to replace the “me” with
the editors username here for the test. I haven’t listed these per
editor as I’m not sure if the editors will want to standardise their
usernames for the test, this is an easy way to test this function and
for the PAs to practice adjusting the search strings also.

 

**Papers for Assignment**

STATUS IS initially submitted AND NO ONE HAS ROLE handling editor  
  
**All papers per editor**

USER me HAS ROLE handling editor  
  
**All active papers per editor**

USER me HAS ROLE handling editor AND STATUS IS NOT in revision AND
STATUS IS NOT withdrawn AND STATUS IS NOT rejected AND STATUS IS NOT
accepted  
  
**Initial submissions per editor**

USER me HAS ROLE handling editor AND STATUS IS initially submitted  
  
**Academic Editor Invitations pending per editor**

USER me HAS ROLE handling editor AND TASK invite academic editor HAS
OPEN INVITATIONS  
  
**Invited full submissions per editor**

USER me HAS ROLE handling editor AND STATUS IS invited for full
submission  
  
**Full Submissions Awaiting Initial Tech Check**

STATUS IS submitted AND TASK initial tech check IS INCOMPLETE  
  
**Awaiting ITC completion (with author)**

STATUS IS checking AND DECISION IS NOT major revision  
  
**Inviting reviewers per editor**

USER me HAS ROLE handling editor AND TASK invite reviewers HAS OPEN
INVITATIONS  
  
**Reviewers assigned per editor**

USER me HAS ROLE handling editor AND STATUS IS submitted AND TASK invite
reviewers IS COMPLETE  
  
**Full submissions in Review (not all complete) per editor**

USER me HAS ROLE handling editor AND NOT ALL REVIEWS COMPLETE  
  
**Full submissions review complete per editor**

USER me HAS ROLE handling editor AND ALL REVIEWS COMPLETE  
  
**In major revision**

STATUS IS in revision AND DECISION IS major revisio**n  
  
Full Submission Awaiting Revision Tech Check**

STATUS IS submitted AND DECISION IS major revision AND TASK revision
tech check IS INCOMPLETE**  
  
Awaiting RTC completion (with author)**

STATUS IS checking AND DECISION IS major revision**  
  
In minor revision**

STATUS IS in revision AND DECISION IS minor revision**  
  
Returned minor revisions**

STATUS IS submitted AND DECISION IS minor revision**  
  
Accepted papers**

DECISION IS accept

## Other Useful Searches

These search examples are not pre-loaded into Aperta but may be saved
for future use.**  
  
Searches by Article Type ("research" may be replaced with other article
types)  
**

TYPE IS research

TYPE IS NOT research**  
  
Searches by  title, title keywords, or DOI, or Preprint DOI  
**

TITLE IS composite abuse scale (AND other things)

DOI IS 1241251 (where id is a DOI or preprint DOI)

DOI IS 10.24196/aarx.0000001 (A full preprint DOI)

**  
Searches by submission date of first version  
**

SUBMISSION DATE &gt; 3 DAYS AGO

SUBMISSION DATE &lt; 3 DAYS AGO

A number of other date queries now work as well, such as "&gt; January
1, 2016", "&gt; 01/01/16", "&gt; yesterday"... Basically try whatever
you're thinking and there's a good chance it'll work.

**  
Searches by submission date of most recent version  
**

VERSION DATE &gt; 3 DAYS AGO

VERSION DATE &lt; 3 DAYS AGO

A number of other date queries now work as well, such as "&gt; January
1, 2016", "&gt; 01/01/16", "&gt; yesterday"... Basically try whatever
you're thinking and there's a good chance it'll work.

**  
Searches by submission status**

STATUS IS published

STATUS IS submitted

STATUS IS withdrawn

STATUS IS NOT submitted

DECISION IS major revision

DECISION IS NOT major revision

STATUS IS rejected OR STATUS IS withdrawn

STATUS IS rejected AND TYPE IS research

STATUS IS NOT unsubmitted  
  
**Searches by review status  
**

ALL REVIEWS COMPLETE

NOT ALL REVIEWS COMPLETE**  
  
Searches users and user roles  
**

USER someuser HAS ROLE president

USER me HAS ROLE president

USER someuser HAS ANY ROLE

USER me HAS ANY ROLE

ANYONE HAS ROLE president**  
  
Searches by tasks**

TASK anytask IS COMPLETE

TASK anytask IS INCOMPLETE

TASK anytask IS NOT COMPLETE

'HAS TASK anytask

HAS NO TASK anytask

TASK anytask HAS BEEN COMPLETE &gt; 1**  
  
Searches by review status**

**NB: **observe that the parentheses are escaped if you dont want them
to denote a separate clause

ALL REVIEWS COMPLETE

NOT ALL REVIEWS COMPLETE

TASK anytask HAS BEEN COMPLETED &gt; 1

TASK anytask IS COMPLETE AND TASK someothertask IS INCOMPLETE

TASK anytask HAS OPEN INVITATIONS

TASK anytask HAS NO OPEN INVITATIONS

TASK review by atest reviewer \\(\#1\\) IS COMPLETE

TASK review by atest author1 \\(\#2\\) IS COMPLETE

TASK review by atest author2 IS INCOMPLETE
