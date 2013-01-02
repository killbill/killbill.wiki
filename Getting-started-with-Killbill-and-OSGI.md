## Equinox console setup

1. Download [Equinox](http://www.eclipse.org/downloads/download.php?file=/equinox/drops/R-3.8.1-201209141800/equinox-SDK-3.8.1.zip) and unzip it
2. To boostrap the console with the minimal set of bundles, create a _config.ini_ file in the **plugins** directory with the following content: `osgi.bundles=file\:org.eclipse.equinox.console_1.0.0.v20120522-1841.jar@start,file:\org.apache.felix.gogo.runtime_0.8.0.v201108120515.jar@start,file:\org.apache.felix.gogo.shell_0.8.0.v201110170705.jar@start`
3. Go to the **plugins** directory and start the console: `java -Xmx2G -XX:MaxPermSize=128m -jar org.eclipse.osgi_3.8.1.v20120830-144521.jar -console`
4. In the console, type `ss` and verify it indicates "Framework is launched." with four bundles active

For debugging, start the console using the -consoleLog flag: `java -Xmx2G -XX:MaxPermSize=128m -jar org.eclipse.osgi_3.8.1.v20120830-144521.jar -console -consoleLog`

### Useful console commands

* Install a bundle: `install file:/path/to/foo.jar`
* `start`
* `stop`
* `uninstall`
* `ss`
* Print bundle dependencies: `diag <id>`

To manually uninstall a bundle: `rm -rf configuration/org.eclipse.osgi/bundles/<id>/`

## Notifications OSGI bundle

1. Build killbill: `mvn clean install`
2. In Equinox, install the notifications bundle: `install file:/path/to/killbill/notifications/target/killbill-notifications-0.1.49-SNAPSHOT.jar`
3. Get the bundle id using `ss`
4. Start it: `start <id>`
5. Stop it: `stop <id>`
6. Uninstall it: `uninstall <id>`

## Build notes

* The bundle jar is created using the `org.apache.felix:maven-bundle-plugin` plugin. The MANIFEST.MF is created automatically, the magic being in the `Import-Package` element of the pom.xml.
* All dependencies, including the MANIFEST.MF, are added into the jar using the assembly plugin (see assembly.xml).
* Gem dependencies are packaged into the gemrepo.jar (eventually added to the bundle via the assembly plugin) via `com.proofpoint.platform:bundler-packaging-plugin`. Note that one currently needs my private version for it to work with ruby 1.9 (1.2-SNAPSHOT), but Matt should be able to cut a release soon.
* You can test the gemrepo jar by requiring it in a ruby script, e.g. `ruby -e 'require "/path/to/killbill/notifications/target/killbill-notifications-0.1.49-SNAPSHOT-gemrepo.jar"; require "rails/commands/server"'`

## Current issues

* Gem leaks: although we bundle all gems in the jar, JRuby still leaks when looking for gems, causing potential issues like:

```
Gem::LoadError: Unable to activate actionmailer-4.0.0.beta, because actionpack-3.2.9 conflicts with actionpack (= 4.0.0.beta)
 raise_if_conflicts at classpath:/META-INF/jruby.home/lib/ruby/shared/rubygems/specification.rb:1637
           activate at classpath:/META-INF/jruby.home/lib/ruby/shared/rubygems/specification.rb:746
```

The current workaround is to uninstall the offending gems and/or switch to another version of ruby without any gem installed (e.g. `rvm install jruby-head` or `rvm upgrade jruby-head` and `rvm use jruby-head`)