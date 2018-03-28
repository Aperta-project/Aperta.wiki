# Improving our Accessibility

Let's make the app more accessible!

It's unlikely that we'll be able to devote the resources required for
giving our app a full accessibility overhaul, but we can implement some
low cost systems for improving our accessibility. It's important to
remember that incremental improvements in accessibility are still
important and impactful!

## Automated accessibility checking

Deque labs makes an automated accessibility testing library called
[aXe](http://www.deque.com/products/axe/) which can be used in a
multitude of different languages and testing frameworks. As far as I can
tell, it essentially checks
for [WCAG](https://en.wikipedia.org/wiki/Web_Content_Accessibility_Guidelines) and
[Section 508](https://www.section508.gov/) compliance. I think we should
use this.

## Step 1: Component coverage

We likely have a large backlog of accessibility issues, so pointing aXe
to an entire page of Aperta will probably be too noisy to be actionable.
We should start by testing individual components, and improving them one
by one. Concretely, we can install
[ember-a11y-testing](https://github.com/ember-a11y/ember-a11y-testing),
then start adding it to our qunit component integration specs. We can
start by just adding it to specs for new components, but we can add it
to older component specs as we touch them for other reasons. One major
complication here is that our qunit specs don't have working CSS.

In case you're wondering, a11y is short-hand for "accessibility" (there
are 11 letters between a and y in "accessibility").

Ticket for setting up accessibility testing infrastructure:  APERTA-7386
- Accessibility: Add a11y addon to ember and use it on one component
IceBox

## Step 2: Page coverage

A lot of accessibility issues only make sense in the context of an
entire page. After we get sufficient component coverage with step 1, we
can try turning on aXe tests in our qunit feature specs, capybara specs,
or QA's selenium specs. This would be like a "feature" coverage versus
step 1's "unit" coverage.

## Step 3: ???

Not sure, I'll be happy if we get through step 2. Maybe we can also talk
about manual device testing, aXe wont catch everything.
