# Client Side Authorization Workflow

Or, "How does the Can Service on the client work"?

  

Undoubtedly you'll come across something like this in a handlebars
template:

```java
{{#if (can "edit" paper)}}
  <a class="contributors-add" {{action "addContributors"}} id="nav-add-collaborators">Add Collaborators</a>
{{/if}}

```

What's actually happening?

1.  The 'can' helper asks the 'can' service to build an Ability based on
    the name of the action and the resource ('edit', and a paper in this
    case)
2.  The 'can' service looks for a Permission record in the store based
    on the name of the resource.  If it doesn't find one locally it
    makes a request  
    to the rails api (see the PermissionsController).  
3.  The PermissionsController uses the [Roles and
    Permissions](Roles_and_Permissions) system to build up a list of
    things the current user can do for the given resource, and returns
    it as a Permission record to the client.
4.  Once we pull down a Permission it stays in the store so we don't
    have to make a new request for each 'can' check
5.  The 'can' service returns the new Ability with its permissions set. 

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
<td><img src="attachments/46500973/46500978.png" class="gliffy-macro-image" /></td>
</tr>
</tbody>
</table></td>
</tr>
</tbody>
</table>

## Attachments:

![](images/icons/bullet_blue.gif){width="8" height="8"} [permission
lookup](attachments/46500973/46500977) (application/gliffy+json)  
![](images/icons/bullet_blue.gif){width="8" height="8"} [permission
lookup.png](attachments/46500973/46500978.png) (image/png)  
