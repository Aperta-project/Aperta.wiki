# Aperta Terminology

**What is this?**

This is a document intended for software developers who are new to
working on Aperta. New developers might not be familiar with some of the
words and acronyms PLOS throws around; and the code itself uses some
specialized terms that can be confusing. This is intended as a place to
pick up some of that vocabulary, to reduce onboarding time. The PLOS
documentation and training team is also working on an [official PLOS
glossary](https://developer.plos.org/confluence/pages/viewpage.action?title=Aperta+Glossary&spaceKey=CXPDT),
which may also be a useful resource when onboarding. 

Please add to, edit, and enhance this list!

Please note that definitions should be descriptive, not aspirational. In
other words, if a term is used to mean something in the code base or
documentation, please describe what it means, not what you would like it
to mean.

Finally, please use the existing terms instead of inventing your own.

<table>
<thead>
<tr class="header">
<th>Term</th>
<th>Term used in codebase</th>
<th>Definition</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>Academic Editor</td>
<td><br />
</td>
<td>For a given manuscript, an expert in the field, external to PLOS, who is invited to coordinate the review, (in the code, <code>paper.editor</code>)</td>
</tr>
<tr class="even">
<td>Aperta</td>
<td><br />
</td>
<td>A system for managing the submission, review, and revision of <strong>manuscript</strong>s to PLOS journals. Intended to replace Editorial Manager</td>
</tr>
<tr class="odd">
<td>Apex</td>
<td><br />
</td>
<td>An external vendor which does typesetting for PLOS. Being exported (Sent) to Apex is the end of a manuscript's lifecycle in Aperta for PLOS Biology manuscripts.</td>
</tr>
<tr class="even">
<td>card</td>
<td><br />
</td>
<td>A single piece of work that can be done with a manuscript. In the code, a card is anything that inherits from the <strong>Task</strong> class. <em>In the QA context</em>, task is differentiated from card based on the UI in which the content is floated. A task context is within the accordion of the Manuscript viewer. A card context is within either the Workflow view, MMT definition view, or task pop-out.</td>
</tr>
<tr class="odd">
<td>corresponding author</td>
<td><br />
</td>
<td>Once a paper is published, the corresponding author is the author who receives any questions, comments or other communication about the paper. It is set in manuscript metadata via a checkbox in the Author <strong>card</strong>.</td>
</tr>
<tr class="even">
<td>Cover Editor</td>
<td><br />
</td>
<td>An external role that covers for the responsibilities of a <strong>Handling Editor</strong> within the scope of a given manuscript, if that Handling Editor is unable to perform them.</td>
</tr>
<tr class="odd">
<td>decision</td>
<td><br />
</td>
<td>At the end of a review cycle, manuscripts can be rejected, accepted, or asked for <strong>revision</strong>. If accepted, the paper is prepared for typesetting by <strong>Apex.</strong> If revision is requested, the <strong>version</strong> is increased and the paper returns to the author to begin another round of submission and review. A paper may have many decisions stretching back over many rounds of review.</td>
</tr>
<tr class="even">
<td>EM / Editorial Manager</td>
<td><br />
</td>
<td>The existing system <strong>Aperta</strong> is designed to replace. EM is software not written by PLOS, and so it changes only very slowly to meet PLOSes changing needs.</td>
</tr>
<tr class="odd">
<td>External Roles</td>
<td><br />
</td>
<td>Creator (author), Collaborator, Reviewer, Academic Editor, Handling Editor, Cover Editor (See also Internal Roles, Helper Roles)</td>
</tr>
<tr class="even">
<td>Handling Editor</td>
<td><br />
</td>
<td>An external role that is responsible for midwifing a manuscript through the process from submission to final decision and, if applicable, export. The assigned <strong>Cover Editor</strong> is a backup for this role.</td>
</tr>
<tr class="odd">
<td>iHat</td>
<td><br />
</td>
<td>Our document conversion service. Uses <strong>oxgarage</strong> and <strong>cloudconvert</strong>.</td>
</tr>
<tr class="even">
<td>Internal Roles</td>
<td><br />
</td>
<td>Internal Roles are Site Admin, Staff Admin, Internal Editor, Publishing Services, Production Staff, Billing Staff (See also External Roles, Helper Roles)</td>
</tr>
<tr class="odd">
<td>manuscript</td>
<td><br />
</td>
<td><p>(ms., mss.) <em>see</em> <strong>paper</strong>. In PLOS parlance, a manuscript is any paper that has not been published.</p></td>
</tr>
<tr class="even">
<td>metadata tasks</td>
<td><br />
</td>
<td> </td>
</tr>
<tr class="odd">
<td>major revision</td>
<td><br />
</td>
<td>A paper send back for <strong>revision</strong> which requires large changes. Cf. <strong>minor version</strong>. Not to be confused with a <strong>major version</strong>.</td>
</tr>
<tr class="even">
<td>major version</td>
<td><br />
</td>
<td>A <strong>version</strong> of a paper after it has been sent back for <strong>revision</strong>. Both <strong>minor revision</strong> and <strong>major revision</strong> trigger a new <strong>major version</strong> of a paper. Cf. <strong>minor version</strong>.</td>
</tr>
<tr class="odd">
<td>minor revision</td>
<td><br />
</td>
<td>A paper send back for <strong>revision</strong> which is not  serious. Cf. <strong>major revision</strong>. Not to be confused with a <strong>minor version</strong>.</td>
</tr>
<tr class="even">
<td>minor version</td>
<td><br />
</td>
<td>A <strong>version</strong> of a paper created after <strong>tech check</strong>.</td>
</tr>
<tr class="odd">
<td>MMT</td>
<td><br />
</td>
<td><p>Manuscript Manager Templates, where the admin defines available cards for each article type. Also known as a <strong>paper type</strong> or <strong>workflow</strong>.</p></td>
</tr>
<tr class="even">
<td>Helper Roles</td>
<td><br />
</td>
<td>The roles Journal Setup Admin, Freelance Editor, Task Participant, Discussion Participant and User. These are auxiliary and only enhance another primary role. (See also Internal Roles, External Roles)</td>
</tr>
<tr class="odd">
<td>oxgarage</td>
<td><br />
</td>
<td>Java application for document transformation.</td>
</tr>
<tr class="even">
<td>paper</td>
<td><br />
</td>
<td>??? State machine? Author's paper? Connector of all Aperta?</td>
</tr>
<tr class="odd">
<td>paper type</td>
<td><br />
</td>
<td>The set of base cards defined in an <strong>MMT</strong> or <strong>workflow</strong> that is applied at creation time to a given <strong>manuscript</strong>. This is the actual label in the Create New Manuscript interface selector.</td>
</tr>
<tr class="even">
<td>revision</td>
<td><br />
</td>
<td>A paper that has been judged not ready for publication after peer review requires <strong>revision</strong>.</td>
</tr>
<tr class="odd">
<td>role</td>
<td><br />
</td>
<td>A role is a defined set of permissions. Roles are assigned to both a User and an Object (a <strong>role scope</strong>)</td>
</tr>
<tr class="even">
<td>Role Scope</td>
<td><br />
</td>
<td><p>Roles can be scoped to: System, Journal, Paper, Task, Discussion Topic or User.</p>
<p>System Roles: Site Admin</p>
<p>Journal Roles: Staff Admin, Internal Editor, Publishing Services, Production Staff, Billing Staff, Freelance Editor, Journal Setup Admin</p>
<p>Paper Roles: Creator, Collaborator, Reviewer, Academic Editor, Handling Editor, Cover Editor</p>
<p>Task Roles: Task Participant</p>
<p>Discussion Roles: Discussion participant</p>
<p>User Roles: User</p></td>
</tr>
<tr class="odd">
<td>slanger</td>
<td><br />
</td>
<td>Open source drop-in replacement for <strong>pusher</strong>.</td>
</tr>
<tr class="even">
<td>snapshot</td>
<td><br />
</td>
<td>Each time the manuscript's <strong>version</strong> changes, some data (currently, the contents of the <strong>metadata tasks</strong>) is copied into a read-only form. <strong></strong> These 'snapshots' are used to display how the manuscript's metadata has changed between versions.</td>
</tr>
<tr class="odd">
<td>Tahi</td>
<td><br />
</td>
<td><em>see</em> <strong>Aperta</strong>. This was formerly the project name. Still used to refer to the frontend code base.</td>
</tr>
<tr class="even">
<td>task</td>
<td><br />
</td>
<td><em>synonym for</em> <strong>card</strong>. Obsolete term used in the codebase. <em>In the QA context</em>, task is differentiated from card based on the UI in which the content is floated. A task context is within the accordion of the Manuscript viewer. A card context is within either the Workflow view, MMT definition view, or task pop-out.</td>
</tr>
<tr class="odd">
<td>tech check</td>
<td><br />
</td>
<td>technical and ethical checks conducted against a manuscript, comes in three cards: Initial, Revision and Final. A failing tech check allows for emailing the author, creating a Changes for Author card to which the authors/collaborators must respond.</td>
</tr>
<tr class="even">
<td>version</td>
<td><br />
</td>
<td>Manuscripts have major and minor version number, which are usually joined with a dot: &quot;2.1&quot;, or &quot;1.3&quot;. Some events in the manuscript's lifecycle are so important that they are marked by increasing the manuscript's version – for instance, when the manuscript fails a <strong>tech check</strong> we increase the minor version, and when a manuscript requires <strong>major revision</strong> or <strong>minor revision</strong> we increase the major version. See <strong>snapshot</strong>.</td>
</tr>
<tr class="odd">
<td>Workflow</td>
<td><br />
</td>
<td>A synonym, and the more modern term for an <strong>MMT</strong> (manuscript manager template).</td>
</tr>
</tbody>
</table>
