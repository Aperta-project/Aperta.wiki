# Developer Testing zone

## How to write tests in Aperta

1.  Write rspec tests for your rails models, controllers, services,
    serializers, etc. Our rspec tests are pretty good and can be used as
    examples.
2.  Write qunit tests for Ember components. We don't have great patterns
    for these
3.  Do not write Ember acceptance tests.
4.  Write Capybara happy path tests if you are developing a brand new
    feature.

------------------------------------------------------------------------

See also [Unit
Tests](https://confluence.plos.org/confluence/display/FUNC/Unit+Tests)
