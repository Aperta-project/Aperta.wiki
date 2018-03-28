# Aperta Feature flags

"Feature flags" are generally used to roll features out gradually. They
should generally not be used support the ability to turn on or off
features of the app that we expect to be configurable forever. For that
purpose it is better to use a configuration on the journal or the
environment.

Current feature flags

-   CARD\_CONFIGURATION: Enables the admin space for card editing
    -   Create:
    -   Enable:
    -   Remove:
-   CAS\_PHASED\_SIGNUP: Enables the new workflows for Reviewer and AE
    invitation allowing users to respond to invitations without having
    to first create an account - needs to be removed now that the roll
    out is complete.  
    -   Create: NA
    -   Enable: NA
    -   Remove: APERTA-11192 - Remove CAS\_PHASED\_SIGNUP feature flag
        Closed
-   CORRESPONDENCE: Enables the link to Correspondence History in the
    paper nav bar
    -   Create:
    -   Enable:
    -   Remove: APERTA-11568 - Delete CORRESPONDENCE feature flag Closed
-   CORRESPONDING\_AUTHOR: Enables 
    -   Create:
    -   Enable:
    -   Remove:
-   EMAIL\_TEMPLATE: Enables the admin of email templates
    -   Create:
    -   Enable: APERTA-11607 - Enable Email Templating Feature Flag
        Closed
    -   Remove:  APERTA-11610 - Delete Email Templating Feature Flag
        Closed
-   HEALTH\_CHECK: Enables a health check through the Kemp load
    balancer - a feature that never worked correctly and is now just
    sitting there like an appendix - should be killed and cleaned up
    some day.  
    -   Create: NA
    -   Enable: NA
    -   Remove:  APERTA-11611 - Delete Health Check Feature Flag and
        code Closed
-   KEEP\_APEX\_HTML: Flag to control the HTML that gets exported to
    APEX
    -   Create:  APERTA-10906 - Stop manipulating HTML in Apex export
        Closed
    -   Enable:  APERTA-11615 - Enable Keep Apex HTML Feature Flag Dev
        Review
    -   Remove:  APERTA-11616 - Delete Keep Apex HTML Feature Flag Dev
        Review
-   PREPRINT: Enables certain preprint features (preprint overlay in
    create sequence)  
    -   Create: APERTA-10961 - Preprint Feature Flag Closed
    -   Enable:
    -   Remove:
-   REVIEW\_DUE\_AT: Enables the scheduling of reminder emails for
    reviewer reports. Seems useless unless REVIEW\_DUE\_DATE is enabled.
    -   Create:
    -   Enable:  APERTA-11614 - Enable Review Due At Feature Flag Closed
    -   Remove: APERTA-12182
-   REVIEW\_DUE\_DATE: Enables the setting of due dates for reviewer
    reports  
    -   Create:
    -   Enable:  APERTA-11613 - Enable Review Due Date Feature Flag
        Closed
    -   Remove: APERTA-12182

When considering a feature flag, the followng three tickets MUST be
created:

1.  Ticket to create the feature flag
2.  Ticket to turn on the feature flag
3.  Ticket to remove the feature flag

This page should be used to track these items per flag.
