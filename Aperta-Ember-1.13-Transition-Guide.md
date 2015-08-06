Please read the 1.13 blog post and 1.x deprecations guide:
http://emberjs.com/blog/2015/06/12/ember-1-13-0-released.html
http://emberjs.com/deprecations/v1.x/

* [Tahi Deprecations](https://github.com/Tahi-project/tahi/wiki/Aperta-Ember-1.13-Transition-Guide#tahi-deprecations)
    * [RadioButtonAction Component](https://github.com/Tahi-project/tahi/wiki/Aperta-Ember-1.13-Transition-Guide#radiobuttonaction-component)
    * [RadioButton Component](https://github.com/Tahi-project/tahi/wiki/Aperta-Ember-1.13-Transition-Guide#radiobutton-component)
    * [ShowIfParent Component](https://github.com/Tahi-project/tahi/wiki/Aperta-Ember-1.13-Transition-Guide#showifparent-component)
* [Testing Components](https://github.com/Tahi-project/tahi/wiki/Aperta-Ember-1.13-Transition-Guide#testing-components)
* [Opening Overlays](https://github.com/Tahi-project/tahi/wiki/Aperta-Ember-1.13-Transition-Guide#opening-overlays)

--
--
# Tahi Deprecations

## RadioButtonAction Component

Deprecated in favor of `RadioButton`. The only difference between the two is what happens on-change:

* `RadioButtonAction` will mutate the state of the `selection` property *and* send an action

* `RadioButton` expects an action to be passed in with the Handlebars action helper. It *does not* mutate state. See [RadioButton](#radiobutton-component) for an example

What ended up happening was a property would be mutated more than once per change.

![Much mutation](http://i.imgur.com/oniZT33.png)

## RadioButton Component

`RadioButton` was only being used in one place (Register Decision). Breaking changes were made to make it the radio input primitive going forward.

It expects an action to be passed in with the Handlebars action helper. `RadioButton` *does not* mutate state. On change, `RadioButton` will execute the action, passing in its `value` property.

``` handlebars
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

## ShowIfParent Component

This component is no longer needed and should be removed. ShowIfParent depends on the `parentView` property to work. It is more reliable and easier to reason when the parent component yields the property to a template.

``` handlebars
{{#question-radio as |selected|}}
  {{#if selected.yes}}Stuff!{{/if}}
{{/question-radio}}
```

--
--
# Testing Components

It's not so bad! You can run individual modules and the tests will refresh on file change:
(from `client` directory)
`ember test --module="RadioButtonComponent" --server`

Or you can filter. For example, run all integration tests:
`ember test --filter="Integration" --server`

When using `moduleForComponent`, passing the `integration: true` flag makes `this` the rendering context for the component. The tests are template-driven, giving you full and intuitive access to all features of components, including passing them block templates, yielding block params, and action handling.

``` javascript
import {
  moduleForComponent,
  test
} from 'ember-qunit';

import hbs from 'htmlbars-inline-precompile';

moduleForComponent('radio-button', 'RadioButtonComponent', {
  integration: true,

  beforeEach() {
    this.set('color', null);
    this.actions = {
      changeColor(color) {
        this.set('color', color);
      }
    };
  }
});

test('it renders', function(assert) {
  assert.expect(1);

  this.render(hbs`
    {{radio-button value="blue"
                   selection=color
                   action=(action "changeColor")}}
  `);

  assert.equal(this.$('input[type=radio]').length, 1);
});
```

--
--
# Opening Overlays

Before, overlays were being opened by calling the `render` method from a Route and closing them with the `closeOverlay` action:

``` javascript
this.render('overlays/someOverlay', {
  into: 'application',
  outlet: 'overlay',
  controller: 'overlays/someOverlay'
});
```

``` javascript
this.send('closeOverlay');
```

There is now an `openOverlay` action (for consistency and a wrapper around the low level render method). `into` is defaulted to 'application' and `outlet` name is defaulted to 'overlay'.

``` javascript
this.send('openOverlay', {
  template: 'overlays/some-overlay',
  controller: 'overlays/some-overlay'
});
```