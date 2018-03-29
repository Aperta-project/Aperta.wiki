# Document Conversion

## Statement of the problem

The primary business object in Aperta is the document. It is the focus
of the publishing process, and unsurprisingly it is involved in almost
every action a user can perform in Aperta.

There are two main considerations in designing a system around
documents. Firstly, we need to maximize the ease of uploading a
document. Barriers in submitting a document will discourage potential
PLOS authors.

Secondly, we need to maximize the usefulness of documents in our
workflow. There are many tasks that must be accomplished during the
publishing process that involve the document. Chiefly, it must be
possible for a document to be read and understood correctly. Secondly,
it must be possible to eventually typeset that document for display on
the web. Also, where possible, it is helpful to extract information from
the document for various purposes (bibliographic, billing, etc.) and to
display differences between versions of those documents. 

Stated more concretely, we're attempting to maximize the inclusiveness
and stability of our upload process while also maintaining the ability
to perform workflow tasks with those documents.

## Methodology

It is generally understood that the input format that an author uploads
will normally not be the best format for accomplishing all workflow
tasks. Therefore we employ a conversion system that transforms incoming
documents into formats which are more appropriate for certain tasks. In
order to design that conversion process, it is helpful to know what we
demand of it. That is, we need to define its inputs and outputs.

### Inputs

These are manuscript inputs that we currently allow

-   .docx
-   .doc

and these are the inputs we're planning on allowing

-   LaTeX
-   PDF

### Outputs

This is a little more nebulous, but I've so-far identified five main
usage modes of documents:

-   PDF download
-   Original manuscript download
-   Typesetting
-   Browser viewing
-   Bibliographic data extraction (identifying title, authors, abstract,
    etc. for populating fields in aperta)

Each of these can be said to have a defined output type associated with
it. In the same order, they are:

-   PDF
-   (whatever the user uploaded)
-   zip package for APEX
-   HTML + images (probably)
-   (right now we use HTML for this purpose)

Without exception, we know that these output documents should faithfully
retain the author's content. However, it's not as important to retain
semantically irrelevant styling. In the discussion below, I've
disregarded the data extraction need since it seemed negotiable for us
at the moment.

## Current Processing Workflow

### .docx/.doc input

Tahi currently only accepts .doc and .docx documents as inputs. Note in
the figure that we accept a .docx file or a .doc file as the main
inputs. The author separately uploads any figure files which are used in
the manuscript.

After processing, the document exists in two intermediate formats: the
original .docx/.doc and the HTML representation of that document. Both
of these formats are useful in the various output formats. For instance,
the HTML file is used to render the PDF.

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
<td><img src="attachments/41593600/41593579.png" class="gliffy-macro-image" /></td>
</tr>
</tbody>
</table></td>
</tr>
</tbody>
</table>

## Conversion processes

### .docx/.doc input

The following diagram shows how we process incoming .docx files. We
convert the document into HTML and attempt to extract its title and
body. This is what's happening inside of the "iHat" box in the diagram
above.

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
<td><img src="attachments/41593600/41593540.png" class="gliffy-macro-image" /></td>
</tr>
</tbody>
</table></td>
</tr>
</tbody>
</table>

The .doc workflow is very similar, but there is an extra step before
"Accept Revisions" where we use Cloud Convert to convert the .doc to a
.docx

## Proposed workflow using PDF/LaTeX as an input

Accepting LaTeX by itself is challenging because the methods of
converting LaTeX into acceptably accurate HTML documents don't seem to
exist (see my other research). So one solution we've considered is to
allow LaTeX uploads, but to expect that the author will also submit a
PDF. That PDF will become the document used for all display purposes.
The TeX files are still included, namely because they are needed in
typesetting.

Developing a PDF-centric workflow has the advantage of supporting
[incoming transfers from
bioRxiv](http://biorxiv.org/submit-a-manuscript), which is a requirement
for Genetics launch, and would be desirable for PLOS Biology. Further,
it would open up options for a PDF-based Initial Submission, like that
already used by potential partners (and actual friendly competitors)
like eLife. Finally, and it could provide a fallback for the review
cycle in the .docx/.doc input case when .docx/.doc -&gt; HTML conversion
performs poorly. 

One outstanding technical challenge in this workflow is to identify the
method by which the PDF will be rendered in the browser. This design
suggests using a tool that runs in the browser that takes PDF files as
an input:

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
<td><img src="attachments/41593600/41593614.png" class="gliffy-macro-image" /></td>
</tr>
</tbody>
</table></td>
</tr>
</tbody>
</table>

One slight variation on this would be to convert the pdf into a format
more readily consumed by the browser. The diagram below shows a workflow
where iHat converts the PDF into either an .html or .svg file. That file
is then be embedded in the manuscript view.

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
<td><img src="attachments/41593600/41593642.png" class="gliffy-macro-image" /></td>
</tr>
</tbody>
</table></td>
</tr>
</tbody>
</table>

### Considering data extraction and diffing

One downside of rendering a PDF directly is that our currently diffing
mechanics rely on .html documents. There are tools which can convert
PDFs into .html, but their structure is convoluted to the point that
effective diffing looks unlikely. This is however and untested
assumption.

For the near-term, we're considering not supporting diffing for PDFs.

Surprisingly, there are actually very effective tools for extracting
data from PDFs. [GROBID](https://github.com/kermitt2/grobid) for
instance is capable of extracting the title, abstract, authors, and
affiliations of PDFs.

### Further research needs

My main question now is how we will manage displaying the PDF in the
browser. We need to determine whether we are converting it to .html/.svg
beforehand, or if we're sending a PDF directly to the browser for
rendering. We desire a tool that maximizes rendering accuracy and
performance. Update: I did some research here: [Rendering PDFs in the
browser](Rendering_PDFs_in_the_browser)

### Hypothetical Future Roadmap

By the time we get to the PLOS ONE launch, PLOS needs to be able to
support both LaTeX and PDF submission (bioRxiv), as well as be able to
output a ready-for-publication PDF for early posting within 24hrs of an
accept. Solving PDF display first would potentially offer us both a
minimal LaTeX submission workflow, as well as a framework for external
transfers. 

1.  display PDF in browser 
    1.  display version but not diff PDF. Diff metadata cards. 
2.  extract title/abstract from PDF upload
3.  allow LaTeX submission including a PDF
    1.  LaTeX submissions would not initially be diffable
4.  revisit diffing of PDF/LaTeX MS
    1.  visual diff, or off-the-shelf product like PDFC
    2.  diff extracted text or html
    3.  support diffing of LaTeX fraction of these submissions via
        latexdiff
5.  enhance extraction of metadata from PDF
6.  pending results of 4 and 5 above, convert doc and docx to a
    high-fidelity PDF representation
    1.  use for browser display
    2.  export as an 'early posting' package for publication on Ambra
        immediately on accept

 

 

 

 

## Attachments:

![](images/icons/bullet_blue.gif){width="8" height="8"}
[ihat-docx](attachments/41593600/41593539) (application/gliffy+json)  
![](images/icons/bullet_blue.gif){width="8" height="8"}
[ihat-docx.png](attachments/41593600/41593540.png) (image/png)  
![](images/icons/bullet_blue.gif){width="8" height="8"}
[ihat-docx](attachments/41593600/41593539) (application/gliffy+json)  
![](images/icons/bullet_blue.gif){width="8" height="8"}
[ihat-docx.png](attachments/41593600/41593540.png) (image/png)  
![](images/icons/bullet_blue.gif){width="8" height="8"}
[ihat-docx](attachments/41593600/41593539) (application/gliffy+json)  
![](images/icons/bullet_blue.gif){width="8" height="8"}
[ihat-docx.png](attachments/41593600/41593540.png) (image/png)  
![](images/icons/bullet_blue.gif){width="8" height="8"}
[ihat-docx](attachments/41593600/41593539) (application/gliffy+json)  
![](images/icons/bullet_blue.gif){width="8" height="8"}
[ihat-docx.png](attachments/41593600/41593540.png) (image/png)  
![](images/icons/bullet_blue.gif){width="8" height="8"}
[ihat-docx](attachments/41593600/41593539) (application/gliffy+json)  
![](images/icons/bullet_blue.gif){width="8" height="8"}
[ihat-docx.png](attachments/41593600/41593540.png) (image/png)  
![](images/icons/bullet_blue.gif){width="8" height="8"}
[ihat-docx](attachments/41593600/41593539) (application/gliffy+json)  
![](images/icons/bullet_blue.gif){width="8" height="8"}
[ihat-docx.png](attachments/41593600/41593540.png) (image/png)  
![](images/icons/bullet_blue.gif){width="8" height="8"}
[ihat-docx](attachments/41593600/41593539) (application/gliffy+json)  
![](images/icons/bullet_blue.gif){width="8" height="8"}
[ihat-docx.png](attachments/41593600/41593540.png) (image/png)  
![](images/icons/bullet_blue.gif){width="8" height="8"} [docx
workflow](attachments/41593600/41593572) (application/gliffy+json)  
![](images/icons/bullet_blue.gif){width="8" height="8"} [docx
workflow.png](attachments/41593600/41593579.png) (image/png)  
![](images/icons/bullet_blue.gif){width="8" height="8"} [docx
workflow](attachments/41593600/41593572) (application/gliffy+json)  
![](images/icons/bullet_blue.gif){width="8" height="8"} [docx
workflow.png](attachments/41593600/41593579.png) (image/png)  
![](images/icons/bullet_blue.gif){width="8" height="8"} [docx
workflow](attachments/41593600/41593572) (application/gliffy+json)  
![](images/icons/bullet_blue.gif){width="8" height="8"} [docx
workflow.png](attachments/41593600/41593579.png) (image/png)  
![](images/icons/bullet_blue.gif){width="8" height="8"} [docx
workflow](attachments/41593600/41593572) (application/gliffy+json)  
![](images/icons/bullet_blue.gif){width="8" height="8"} [docx
workflow.png](attachments/41593600/41593579.png) (image/png)  
![](images/icons/bullet_blue.gif){width="8" height="8"}
[pdf-input-render-pdf](attachments/41593600/41593613)
(application/gliffy+json)  
![](images/icons/bullet_blue.gif){width="8" height="8"}
[pdf-input-render-pdf.png](attachments/41593600/41593614.png)
(image/png)  
![](images/icons/bullet_blue.gif){width="8" height="8"}
[pdf-input-render-pdf](attachments/41593600/41593613)
(application/gliffy+json)  
![](images/icons/bullet_blue.gif){width="8" height="8"}
[pdf-input-render-pdf.png](attachments/41593600/41593614.png)
(image/png)  
![](images/icons/bullet_blue.gif){width="8" height="8"}
[pdf-input-render-pdf](attachments/41593600/41593613)
(application/gliffy+json)  
![](images/icons/bullet_blue.gif){width="8" height="8"}
[pdf-input-render-pdf.png](attachments/41593600/41593614.png)
(image/png)  
![](images/icons/bullet_blue.gif){width="8" height="8"}
[pdf-input-html-svg](attachments/41593600/41593645)
(application/gliffy+json)  
![](images/icons/bullet_blue.gif){width="8" height="8"}
[pdf-input-html-svg.png](attachments/41593600/41593642.png)
(image/png)  
![](images/icons/bullet_blue.gif){width="8" height="8"}
[pdf-input-html-svg](attachments/41593600/41593645)
(application/gliffy+json)  
![](images/icons/bullet_blue.gif){width="8" height="8"}
[pdf-input-html-svg.png](attachments/41593600/41593642.png)
(image/png)  
