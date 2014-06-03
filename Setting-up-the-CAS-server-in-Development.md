Setup CAS Server Instructions

- Execute Ruby Script
  - `bin/install_cas.rb` # this will download, compile, and install the CAS server and install Tomcat
- `catalina run` will start the server.

If you feel the urge to modify the xml configuration files for the server, you can find them in `RAILS_ROOT/tmp/cas-server-3.5.2.1/cas-server-webapp/scr/main/webapp/WEB-INF`.  Just run `bin/update_cas.rb` after you're done to apply the changes.

You can find more info on supporting oauth via CAS at [their wiki](https://wiki.jasig.org/display/CASUM/OAuth)  