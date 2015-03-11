## Ember

To debug Ember/JS problems in Tahi, first apply the following patch (if not already applied):

https://github.com/Tahi-project/tahi/pull/891

### Chrome

Use Chrome DevTools. Errors should appear in the console, with a backtrace that should include the original source files (lines are found via sourcemap).

### Firefox

Use the Web Developer Tools. Line numbers printed in the console will *not* be sourcemapped, and will *not* have the correct line numbers in the original source code. However, if you enable "Pause on Exceptions" in the debugger, errors thrown by Tahi will be caught, and you will see the line number in the original source code.