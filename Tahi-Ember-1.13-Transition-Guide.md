Coming soon...


http://emberjs.com/blog/2015/06/12/ember-1-13-0-released.html

# Deprecations

## RadioButtonAction Component

**Deprecated** in favor of RadioButton. The only difference between the two is what happens on-change:

* `RadioButtonAction` will mutate the state of the `selection` property *and* send an action.

* `RadioButton` expects an action to be passed in with the Handlebars action helper. `RadioButton` *does  not* mutate state. See [RadioButton](#radiobutton-component) for an example


## RadioButton Component

`RadioButton` was only being used in one place (Register Decision). Breaking changes were made to make it the radio input primitive going forward.

It expects an action to be passed in with the Handlebars action helper. `RadioButton` *does not* mutate state. On change, `RadioButton` will execute the action, passing in its `value` property.

``` Handlebars
<h1>Are you hungry?</h1>
<label>
  {{radio-button name="hungry" value="yes" selection=hungry
                 action=(action "changeHunger")}}
  Totes
</label>
<label>
  {{radio-button name="hungry" value="no" selection=hungry
                 action=(action "changeHunger")}}
  Nopes
</label>
```