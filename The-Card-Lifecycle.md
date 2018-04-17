# The Card Lifecycle

## Card States

Cards move through a number of states as they're created and put into
use.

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
<td><img src="attachments/55544632/55544636.png" class="gliffy-macro-image" /></td>
</tr>
</tbody>
</table></td>
</tr>
</tbody>
</table>

  

### Draft

All Cards are created in a draft state.  Draft Cards are light blue in
the admin UI.

![](attachments/55544632/55544692.png){height="150"}

A draft Card can't be added to any Workflow Templates or to any
Workflows.  Saving a draft Card will overwrite its contents.  Users are
expected to enter some historical commentary when they publish a Card.

![](attachments/55544632/55544698.png){height="250"}

  

### Published

Once a Card is published it can be added to Workflow Templates and
Workflows. Published cards are dark blue in the admin UI.

![](attachments/55544632/55544699.png){height="150"}

### Published With Changes

If a user saves changes to a published card, it goes into the "published
with changes" state.

![](attachments/55544632/55544700.png){height="145"}

A published card will only have 1 draft of its next version at any given
time.  Users can discard that draft or publish the new version.
**Publishing a new version will not affect papers that have the current
version. **The new version will only be applied to newly submitted
papers. This is discussed further in the **Card Versioning** section.

### Archived

Archived Cards can't be added to any new papers, but they will continue
to exist on papers that are in flight.

  

## Card Versioning

A given Card can have many versions that exist side by side in Aperta. 
When a Paper is created, the latest version of each Card specified in
the Workflow Template will be added to the Paper.  The same is true when
a Card is manually added to a Workflow after a Paper has been created. 
The lastest version is the one that will be added.  

When an administrator publishes a new version of a Card, existing Papers
will keep their (older) version of the Card.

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
<td><img src="attachments/55544632/55545034.png" class="gliffy-macro-image" /></td>
</tr>
</tbody>
</table></td>
</tr>
</tbody>
</table>

The "immutable" versioning scheme we chose has some benefits and
drawbacks.  Users enter specific answers based on the content of a
Card's version.  If we tried to "migrate" those answers from version 1
to version 2, for instance, there's a chance that the original answers a
user posed for version 1 would not make sense for version 2.  Staff
would have to decide what constituted a "breaking" change in that case. 
End users might or might not have to re enter their answers, or check to
see that their answers were migrated correctly during a version change. 
The immutable versioning scheme keeps the user experience simple.  It
also makes the implementation simple.

A drawback to the immutable versioning scheme is that a content change
on par with fixing a typo also warrants a new Card version.  If
administrators *really* wish to change the content of a version that's
being used by papers in the system, they'll still need to ask the Aperta
development team to write a data migration to do so.

  

  

  

## Attachments:

[Card
States](attachments/55544632/55544693) (application/gliffy+json)  
[Card
States.png](attachments/55544632/55544694.png) (image/png)  
[Screen Shot
2017-12-14 at 5.06.11 PM.png](attachments/55544632/55544692.png)
(image/png)  
[Card
States](attachments/55544632/55544635) (application/gliffy+json)  
[Card
States.png](attachments/55544632/55544636.png) (image/png)  
[Screen Shot
2017-12-14 at 5.12.28 PM.png](attachments/55544632/55544698.png)
(image/png)  
[Screen Shot
2017-12-14 at 5.16.59 PM.png](attachments/55544632/55544699.png)
(image/png)  
[Screen Shot
2017-12-14 at 5.18.07 PM.png](attachments/55544632/55544700.png)
(image/png)  
[Card
Versioning](attachments/55544632/55545037) (application/gliffy+json)  
[Card
Versioning.png](attachments/55544632/55545038.png) (image/png)  
[Card
Versioning](attachments/55544632/55545033) (application/gliffy+json)  
[Card
Versioning.png](attachments/55544632/55545034.png) (image/png)  
