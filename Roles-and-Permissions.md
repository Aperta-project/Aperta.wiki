# Roles and Permissions

[Original presentation](attachments/37492908/46501004.pdf) - Slide deck
for communicating the original architecture design.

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
<td><img src="attachments/37492908/37750728.png" class="gliffy-macro-image" /></td>
</tr>
</tbody>
</table></td>
</tr>
</tbody>
</table>

 

The goal of roles and permissions is to provide a data model that can
support the needs of authorization in a consistent, generic, and
meaningful way.

It frames authorization in the following ways:

-   All authorization is handled through assignments:
    -   Assignment(s) can be thought of as an authorization triplet as
        they define:
        -   a **user**
        -   a **thing** the user is being assigned to (e.g. Journal,
            Paper, Task, etc)
        -   a **role** that applies to the user and thing assignment.
-   Role(s) themselves can be broken down further into it's own kind of
    permission triplet:
-   -   a **role** (which is nothing more than a human grokkable term
        for understanding combinations of permissions, e.g. Staff,
        Author, Reviewer, etc.)
    -   a **journal** for which this role is applicable (different
        journals can have roles with the same name)
    -    **permission**(s) which represents the most granular form of
        consent that the system (Aperta) knows about. These are
        system-defined, not user-defined.
    -   \_**state**(s) which signify when a particular permission
        applies. E.g. "paper:submitted" may indicate that a permission
        should only be applied when a paper is in the submitted state.

#### Authorization is hierarchical

One other thing observed at the dev summit is that authorization is
hierarchical in nature, e.g.:

-   The system is the highest level of the hierarchy (e.g. system admin)
-   A journal is the next level down (e.g. journal editor, staff)
-   A paper is a level down from the journal (e.g. author)
-   A task is a level down from a paper (e.g. reviewer, billing user)

All permissions cascade down.

###  The Different Kinds of Authorization

-   Direct Assignment: a user needs to access something they themselves
    have a direct assignment to. E.g. a user needs to be able to edit a
    paper they are authoring. This is the simplest kind of
    authorization.
-   Inherited Access: a staff user may not have a direct assignment to a
    paper, but they may have a permission on the journal which grants
    them access to the paper.
-   Scope-based Access: a user may be assigned to a particular thing
    (e.g. a journal, paper, or task), but their permission may be scoped
    to a particular level of the hierarchy. For example, users with the
    Billing Staff role are assigned to the journal, but their
    information is scoped to the "task" level, specifically the billing
    task.

### Scope-based Access

Here's a more detailed look at scoped-based access provided by @egh.

The assignments table assigns a person to a role for a particular
\*thing\*. Permissions themselves each have a \*scope\* (e.g. task,
paper, or journal).

#### Example 1: Scope is broader than its target

If the \*scope\* is broader than the target, it applies to the parent.
For example, say Jane Doe is assigned to the task 1234 with the role
"Reviewer" and that the "Reviewer" role has a \`read\` permission with
the scope \`paper\`. This means that Jane Doe can read the paper that
the task is part of.

#### Example 2: Scope is narrower than its target

If the **scope** is narrower than the target, it applies to \*all\*
children. For example, if John Doe is assigned to the Yeti journal with
the role "Staff" and the "Staff" role has the permission "edit" with the
scope "task" then John Doe can edit all tasks in the all papers in the
Yeti journal.

#### Some open questions

-   If all tasks are part of a paper, how does author access only part
    of the paper?
-   What is the relationship of workflow to permissions, e.g. Paper is
    not editable when in review

