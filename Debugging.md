## Ember

To debug Ember/JS problems in Tahi, follow these guidelines.

First, do not throw strings, e.g. `throw "hello";` (see http://www.devthought.com/2011/12/22/a-string-is-not-an-error/)

The backtrace will be lost when the error is caught & rethrown.

Second, Firefox does not work properly at the moment with rethrown error backtraces (see https://github.com/Tahi-project/tahi/issues/897). So for the moment, use Chrome.

### Chrome

Use Chrome DevTools. Errors should appear in the console, with a backtrace that should include the original source files (lines are found via sourcemap).
