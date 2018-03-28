# Recover uploaded manuscripts

This is for recovering a past manuscript after uploading a replacement.
If anyone accidentally replaced an existing manuscript, these steps will
restore the previous version.

## Step-by-step guide

On the system with the accidental upload:

1.  Load up `rails console`
2.  Load up your paper and load up the history,
    e.g. `paper.file.versions`.
3.  Re-ify the version: `model = version.reify` (This doesn't persist
    the change, just makes the version
    an `ManuscriptAttachment` instance)
4.  Now restore the reified version by saving it: `model.save`  
    1.  You can also do this by assigning the the reified attachment
        to `Paper#file`,
        e.g.`paper.file = paper.file.previous_version` because this will
        automatically issue a save. 
    2.  ff you restore a previous version that had pointed to the same
        file then *nothing will happen*.

## Questions & Answers

Common questions and concerns follow. Feel free to add your own!

### What happens when I save?

After saving a `ManuscriptAttachment`, hooks will run to kick off an
iHat job to reprocess the manuscript. This updates the HTML view of the
manuscript.

### Can I see more than one past version?

Yes. by using ManuscriptAttachments's versions list. This is a simple
vector of the paper versions that can be accessed directly or using
the[paper\_trail api](https://github.com/airblade/paper_trail).

**Exploring Versions**

```ruby
# Grab a paper
paper = Paper.find(12)
 
# versions is just a vector of PaperTrail::Versions
paper.file.versions.count
 => 4
paper.file.versions
 => [#<PaperTrail::Version:0x... id: 2, item_type: "Attachment", item_id: 20, event: "create", whodunnit: nil, object: <YAML>, created_at: ...>, ...]
 
# You can get previous versions easily
paper.file.previous_version
 => #<ManuscriptAttachment ... >
paper.file.version_at(3.days.ago)
 => #<ManuscriptAttachment ... >
 
# You can check if the Attachment you have is the live one.
paper.file.live?
 => true
file = paper.file.previous_version
file.live?
 => false
```

 

### How are `ManuscriptAttachment` versions different from revisions?

Revisions are numbered versions of a manuscript made upon a decision.
Depending the decision, a major or minor number are incremented. They
can also revert with a rescind of a decision. Consider this a snapshot
in time.

Manuscript versions are made every time a new manuscript is uploaded.
The act of saving the new manuscript creates a new past version that can
be retrieved if necessary.
