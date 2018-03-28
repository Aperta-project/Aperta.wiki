# Email Template Administration

### Introduction

Email templates contain the base content that is later rendered into
emails sent from Aperta. Email template content forms the basis of the
actual email that will be sent by staff when performing tasks such as
sending decision letters, inviting reviewers, or sending late reminders.

### The Interface

To edit an email template:

1.  click Admin on the top navbar
2.  click the Emails icon
3.  choose the email template that you want to edit and click the pencil
    icon

![](attachments/51939796/51939892.png){height="250"}

  

You will arrive on the email template form as shown below:

![](attachments/51939796/51939884.png)

  

### Formatting Content

Like many emails, the emails from Aperta are marked up with HTML.  Most
email readers strip many HTML tags from incoming email so it is best to
use simple HTML tags to give recipients a consistent experience. Simple,
commonly-used HTML tags include:

&lt;p&gt;&lt;/p&gt; -
[paragraph](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/p)
- surrounds the content with some vertical space

&lt;br/&gt; - [line
break](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/br) -
creates a new line

&lt;strong&gt;&lt;/strong&gt; -
[strong](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/strong)
- renders content in **bold**

&lt;em&gt;&lt;/em&gt; -
[emphasis](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/em)
- renders content in *italics*

&lt;u&gt;&lt;/u&gt; -
[underline](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/u)
- renders content <span class="underline">underlined</span>

### Inserting Data

Emails can be marked up with merge fields, which are placeholders for
relevant data. For example, the paper title is often relevant. An email
template that contains *{{ manuscript.title }}*, when rendered, replaces
this merge field with the actual paper title. Merge fields are always
wrapped in double curly braces: *{{ example }}*

When editing an email template the available merge fields are listed to
the right of the form. It is a reference that you can copy and paste
into the email template.

Some merge fields represent not a single value but a list, such as the
editors on a paper.  You might insert all editor names, for example, by
"looping" over the editors:

{% for academic\_editor in manuscript.academic\_editors %}  
  You can email {{ academic\_editor.first\_name }} {{
academic\_editor.last\_name }}   
  at {{ academic\_editor.email }}  
{% endfor %}

To show content when a condition is met, use *{% if %}* tags:

{% if manuscript.title %}  
  {{ manuscript.title }}  
{% endif %}

To show alternate content, use the *{% else %}* tag:

{% if manuscript.editor %}  
  {{
manuscript.editor.first\_name }} {{ manuscript.editor.last\_name }}  
{% else %}  
  \[EDITOR NAME HERE\]  
  
  \[EDITOR TITLE HERE\]  
  
{% endif %}

The templating technology that we use is called Liquid and it has more
tags. If you are comfortable with email templating you can view the
Liquid
documentation [here](https://shopify.github.io/liquid/basics/introduction/).

### Downstream Usage of Email Templates

Email templates are rendered to actual emails throughout Aperta.
Depending on the scenario, staff may have the opportunity to refine the
email before sending. When registering a decision, for example, staff
chooses from a set of decision letters, all of which have been rendered
from email templates, and edits the email. In other scenarios, emails
are sent automatically with no staff review - Review Reminder emails,
for example.

Example of a rendered email template being used in the Register Decision
task:

![](attachments/51939796/51939911.png)

  

## Attachments:

![](images/icons/bullet_blue.gif){width="8" height="8"} [Screen Shot
2017-09-15 at 4.20.39 PM.png](attachments/51939796/51939798.png)
(image/png)  
![](images/icons/bullet_blue.gif){width="8" height="8"} [Screen Shot
2017-09-18 at 4.07.38 PM.png](attachments/51939796/51939884.png)
(image/png)  
![](images/icons/bullet_blue.gif){width="8" height="8"} [Screen Shot
2017-09-18 at 4.14.58 PM.png](attachments/51939796/51939892.png)
(image/png)  
![](images/icons/bullet_blue.gif){width="8" height="8"} [Screen Shot
2017-09-18 at 4.45.22 PM.png](attachments/51939796/51939897.png)
(image/png)  
![](images/icons/bullet_blue.gif){width="8" height="8"} [Screen Shot
2017-09-18 at 4.54.06 PM.png](attachments/51939796/51939902.png)
(image/png)  
![](images/icons/bullet_blue.gif){width="8" height="8"} [Screen Shot
2017-09-18 at 4.55.34 PM.png](attachments/51939796/51939903.png)
(image/png)  
![](images/icons/bullet_blue.gif){width="8" height="8"} [Screen Shot
2017-09-18 at 5.08.47 PM.png](attachments/51939796/51939906.png)
(image/png)  
![](images/icons/bullet_blue.gif){width="8" height="8"} [Screen Shot
2017-09-18 at 5.15.14 PM.png](attachments/51939796/51939913.png)
(image/png)  
![](images/icons/bullet_blue.gif){width="8" height="8"} [Screen Shot
2017-09-18 at 5.15.14 PM.png](attachments/51939796/51939911.png)
(image/png)  
