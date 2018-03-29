# How We Pull Request

Code review is not a distraction from your real job of writing code –
review is part of writing code. It's OK if it takes time; it's OK if
there's a lot of back-and-forth before something gets merged. Perfer et
obdura, and quality will come of it.

  

## Do I need a JIRA ticket? (empowerment!)

Sometimes Developers will find stuff in our code that can be easily
fixed and doesn't require all the ceremony and process of a JIRA ticket.
For instance, I can think of a few things where it took me longer to
write the JIRA ticket than it took me to actually fix the problem in our
code. We want to feel empowered to make small improvements to our
codebase so I think it makes sense to lower the barrier to making these
types of changes. However, we want to make sure that we aren't going
overboard with these types of developer-guided changes and start losing
sight of our prioritized backlog.

So we've worked on a policy that should make it clear to developers when
they need JIRA ticket or not. If you see something that you want to fix,
before you do anything, ask yourself these three questions: 

1.  Will a tracked record of the change in JIRA be useful?
2.  Will the change benefit from QA?
3.  Will the change take more than an hour to complete?

If you answer "no" to all of these questions, then go ahead and make a
PR without a JIRA ticket. Otherwise, create a JIRA ticket and wait until
the ticket gets added to a sprint before you (or some other dev) start
implementing it.

Examples of things that probably **don't** need JIRA tickets:

-   README updates
-   developer tooling changes (bin/setup, etc)
-   Rubocop/eslint fixes

Examples of things that probably **do** need JIRA tickets:

-   Large scale refactoring. Small scale clean-ups are encouraged, but a
    large scale refactoring should probably go through QA. Use your
    judgement.
-   Fixing user-facing bugs. This is a tricky one, we want bugs to be
    fixed, but it also seems nice to have a record of what we fixed in
    JIRA.
-   Fixing everything that's wrong in Aperta (Since this will certainly
    take longer than 1 hour).

Keep in mind, that we still expect **all **PRs to go through a code
review and pass in CircleCI.

## How to create a Pull Request

1.  Please format your commit messages according to [Git commit message
    style
    guide](https://confluence.plos.org/confluence/display/FUNC/Git+commit+message+style+guide)
2.  Please rebase out "WIP" commits
3.  Push your feature branch to github. Name the branch according to our
    project conventions: 
    1.  If it's a feature:  `features/APERTA-1234-add-cool-feature`
    2.  if it's a bugfix: `bugs/APERTA-1234-fix-a-horrible-bug`
    3.  if it's a task: `chores/APERTA-1234-refactor-some-messy-thing`
4.  Go to github and create a new pull request against master
5.  Update the title of the Pull Request to be something meaningful
6.  Update the description of the Pull Request. There's a template in
    here that you should go through and replace placeholder content with
    your own. There is also an Author checklist that you should go
    through. Before your PR is ready for review, you should either tick
    or strikethrough ever checkbox in the Author checklist.
7.  Apply the "needs review" tag to your PR.
8.  Click the "Pull Request filed" button on the corresponding JIRA
    ticket.
9.  Find a reviewer for your PR. Blasting the HipChat room or announcing
    you need a reviewer in standup is a good tactic. You can also bug
    somebody directly. It's the responsibility of the Author to ensure
    there is a reviewer for their PR.
10. Be attentive to your reviewer's questions/comments and request for
    changes. If your PR has the label "needs submitter response" then
    you need to respond.
11. When the review is finished:
    1.  ensure that any outstanding github reviews are accepted
    2.  remove the "in review" label and add "needs PO acceptance"
        label.
    3.  click the "CR complete" button on the corresponding ticket
        in JIRA
12. Wait for a PO to accept your ticket. When the PO accepts, they will:
    1.  remove the "needs PO acceptance" label and add the "merge when
        green" label
    2.  click the "Accept" button on the corresponding ticket in JIRA
13. Merge your ticket
    1.  First merge master into your feature branch and make sure tests
        pass.
    2.  Then merge your feature branch into master and make sure tests
        pass.
14. Delete your branch from github once it's been merged

## How to review a Pull Request

1.  When the reviewer starts reviewing:
    1.  The reviewer removes the "needs review" tag and adds the "in
        review" tag
    2.  The reviewer assigns themselves as a "Reviewer" of the PR
    3.  The reviewer assigns themselves as an "Assignee" of the PR  
        ![](attachments/37490008/44926411.png){height="250"}
2.  The reviewer reviews. See [Improving Aperta Code Review
    Process](Improving_Aperta_Code_Review_Process) for guidelines on how
    to review.
3.  When done reviewing, the reviewer should leave a github review which
    either requests changes or accepts the PR. If the reviewer requests
    changes, the submitter will be blocked from merging their PR until
    the reviewer accepts their followup changes.  
    ![](attachments/37490008/44926412.png){height="250"}
4.  Use the "needs submitter response" and "needs reviewer response"
    labels to help keep track of who is doing what.

## Simple rules for great pull requests:

### Before you pull:

-   -   Try to tell a story with your commits; rebase any WIP commits. 

<!-- -->

-   -   Make sure attribution is correct on all the commits; folks will
        be \`blame\`ing your code when they have questions.

### Writing the description:

-   -   Fill in the template

    -   If there are checkboxes that are not applicable, delete them.

### Before adding the 'needs review' label:

-   -   Review the whole diff yourself; make sure you haven't committed
        anything you didn't mean to.

<!-- -->

-   -   Wait; make sure CircleCI is happy. The PR is your responsibility
        until it passes automated test -- even if you just added 'one
        more tiny fix'.

## Simple rules for great PR reviews:

### Before you begin:

-   -   Assign yourself to the PR.   
          
    -   Look for a PR that's labelled 'needs review'.

<!-- -->

-   -   Read the associated Pivotal/JIRA story, and all the comments.

<!-- -->

-   -   Read the description, and check the reviewer task list. Have
        others looked at this PR? What still needs to be done?

### As you review:

-   -   Check tasks off the reviewer tasks list as you do them. You
        don't have to do all of them yourself, or in one sitting -- but
        make sure people know what \*has\* been done.

<!-- -->

-   -   Make comments! Even if it's just 'Ooh, I like this' or 'Aw, what
        a bummer, but I don't see another way, either', commenting is an
        important tool for making sure you actually understand what the
        PR is doing.

<!-- -->

-   -   Feel free to pull someone in specifically. If you see a section
        of code that So-and-so is an expert in, @mention them and get
        them involved.

<!-- -->

-   -   If you strongly recommend changes, remove the 'needs review'
        label. The author can add it back when you're all happy with the
        code.

<!-- -->

-   -   Consider what is being solved, does the solution make sense?

<!-- -->

-   -   Does the responsibility of the code seem to be distributed well?

<!-- -->

-   -   Are things named well?

<!-- -->

-   -   Are there any edge cases or conditionals that need tests?

<!-- -->

-   -   Author and reviewer, remember: critique is critique of code, not
        people;  keep calm and take all conversation in good faith.  
          
    -   When you test the feature locally, strongly consider using data
        from staging or production; it's time consuming to create a
        really complex and realistic example paper locally. 

### When to Merge:

-   -   Wait for the Product Owner to sign off
    -   Merge when the tests are green and the reviewer task checklist
        is complete.     

## JIRA Workflow and GitHub Labels:      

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
<td><img src="attachments/37490008/42568621.png" class="gliffy-macro-image" /></td>
</tr>
</tbody>
</table></td>
</tr>
</tbody>
</table>

------------------------------------------------------------------------

See also [Improving Aperta Code Review
Process](Improving_Aperta_Code_Review_Process)

## Attachments:

![](images/icons/bullet_blue.gif){width="8" height="8"} [JIRA and
GitHub](attachments/37490008/42568623) (application/gliffy+json)  
![](images/icons/bullet_blue.gif){width="8" height="8"} [JIRA and
GitHub.png](attachments/37490008/42568621.png) (image/png)  
![](images/icons/bullet_blue.gif){width="8" height="8"} [JIRA and
GitHub.html](../37490008/) (text/html)  
![](images/icons/bullet_blue.gif){width="8" height="8"} [JIRA and
GitHub](attachments/37490008/42568623) (application/gliffy+json)  
![](images/icons/bullet_blue.gif){width="8" height="8"} [JIRA and
GitHub.png](attachments/37490008/42568621.png) (image/png)  
![](images/icons/bullet_blue.gif){width="8" height="8"} [JIRA and
GitHub.html](../37490008/) (text/html)  
![](images/icons/bullet_blue.gif){width="8" height="8"} [JIRA and
GitHub](attachments/37490008/42568623) (application/gliffy+json)  
![](images/icons/bullet_blue.gif){width="8" height="8"} [JIRA and
GitHub.png](attachments/37490008/42568621.png) (image/png)  
![](images/icons/bullet_blue.gif){width="8" height="8"} [JIRA and
GitHub.html](../37490008/) (text/html)  
![](images/icons/bullet_blue.gif){width="8" height="8"} [JIRA and
GitHub](attachments/37490008/42568623) (application/gliffy+json)  
![](images/icons/bullet_blue.gif){width="8" height="8"} [JIRA and
GitHub.png](attachments/37490008/42568621.png) (image/png)  
![](images/icons/bullet_blue.gif){width="8" height="8"} [JIRA and
GitHub.html](../37490008/) (text/html)  
![](images/icons/bullet_blue.gif){width="8" height="8"} [JIRA and
GitHub](attachments/37490008/42568623) (application/gliffy+json)  
![](images/icons/bullet_blue.gif){width="8" height="8"} [JIRA and
GitHub.png](attachments/37490008/42568621.png) (image/png)  
![](images/icons/bullet_blue.gif){width="8" height="8"} [JIRA and
GitHub.html](../37490008/) (text/html)  
![](images/icons/bullet_blue.gif){width="8" height="8"} [JIRA and
GitHub](attachments/37490008/42568623) (application/gliffy+json)  
![](images/icons/bullet_blue.gif){width="8" height="8"} [JIRA and
GitHub.png](attachments/37490008/42568621.png) (image/png)  
![](images/icons/bullet_blue.gif){width="8" height="8"} [JIRA and
GitHub.html](../37490008/) (text/html)  
![](images/icons/bullet_blue.gif){width="8" height="8"} [JIRA and
GitHub](attachments/37490008/42568623) (application/gliffy+json)  
![](images/icons/bullet_blue.gif){width="8" height="8"} [JIRA and
GitHub.png](attachments/37490008/42568621.png) (image/png)  
![](images/icons/bullet_blue.gif){width="8" height="8"} [JIRA and
GitHub.html](../37490008/) (text/html)  
![](images/icons/bullet_blue.gif){width="8" height="8"} [JIRA and
GitHub](attachments/37490008/42568623) (application/gliffy+json)  
![](images/icons/bullet_blue.gif){width="8" height="8"} [JIRA and
GitHub.png](attachments/37490008/42568621.png) (image/png)  
![](images/icons/bullet_blue.gif){width="8" height="8"} [JIRA and
GitHub.html](../37490008/) (text/html)  
![](images/icons/bullet_blue.gif){width="8" height="8"} [JIRA and
GitHub](attachments/37490008/42568623) (application/gliffy+json)  
![](images/icons/bullet_blue.gif){width="8" height="8"} [JIRA and
GitHub.png](attachments/37490008/42568621.png) (image/png)  
![](images/icons/bullet_blue.gif){width="8" height="8"} [JIRA and
GitHub.html](../37490008/) (text/html)  
![](images/icons/bullet_blue.gif){width="8" height="8"} [JIRA and
GitHub](attachments/37490008/42568623) (application/gliffy+json)  
![](images/icons/bullet_blue.gif){width="8" height="8"} [JIRA and
GitHub.png](attachments/37490008/42568621.png) (image/png)  
![](images/icons/bullet_blue.gif){width="8" height="8"} [JIRA and
GitHub.html](../37490008/) (text/html)  
![](images/icons/bullet_blue.gif){width="8" height="8"} [JIRA and
GitHub](attachments/37490008/42568623) (application/gliffy+json)  
![](images/icons/bullet_blue.gif){width="8" height="8"} [JIRA and
GitHub.png](attachments/37490008/42568621.png) (image/png)  
![](images/icons/bullet_blue.gif){width="8" height="8"} [JIRA and
GitHub.html](../37490008/) (text/html)  
![](images/icons/bullet_blue.gif){width="8" height="8"} [JIRA and
GitHub](attachments/37490008/42568623) (application/gliffy+json)  
![](images/icons/bullet_blue.gif){width="8" height="8"} [JIRA and
GitHub.png](attachments/37490008/42568621.png) (image/png)  
![](images/icons/bullet_blue.gif){width="8" height="8"} [JIRA and
GitHub.html](../37490008/) (text/html)  
![](images/icons/bullet_blue.gif){width="8" height="8"} [JIRA and
GitHub](attachments/37490008/42568623) (application/gliffy+json)  
![](images/icons/bullet_blue.gif){width="8" height="8"} [JIRA and
GitHub.png](attachments/37490008/42568621.png) (image/png)  
![](images/icons/bullet_blue.gif){width="8" height="8"} [JIRA and
GitHub.html](../37490008/) (text/html)  
![](images/icons/bullet_blue.gif){width="8" height="8"} [JIRA and
GitHub](attachments/37490008/42568623) (application/gliffy+json)  
![](images/icons/bullet_blue.gif){width="8" height="8"} [JIRA and
GitHub.png](attachments/37490008/42568621.png) (image/png)  
![](images/icons/bullet_blue.gif){width="8" height="8"} [JIRA and
GitHub.html](../37490008/) (text/html)  
![](images/icons/bullet_blue.gif){width="8" height="8"} [tahi 2017-03-21
12-52-04.png](attachments/37490008/44926407.png) (image/png)  
![](images/icons/bullet_blue.gif){width="8" height="8"} [tahi 2017-03-21
12-52-23.png](attachments/37490008/44926409.png) (image/png)  
![](images/icons/bullet_blue.gif){width="8" height="8"} [tahi 2017-03-21
12-53-19.png](attachments/37490008/44926411.png) (image/png)  
![](images/icons/bullet_blue.gif){width="8" height="8"} [tahi 2017-03-21
12-59-32.png](attachments/37490008/44926412.png) (image/png)  

