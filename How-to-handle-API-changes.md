# Overview

There are 2 types of API changes in Kill Bill:
* [killbill-api](https://github.com/killbill/killbill-api) : Those are the API offered by Kill Bill (library). As an example, the JAXS layer which is offering the rest API relies on the killbill-api.
* [killbill-plugin-api](https://github.com/killbill/killbill-plugin-api) : Those are the API the plugins need to implement, so Kill Bill can interract with the plugins.

In both cases the following steps need to happen:

1. Update the code (api and implementation(s) of api in repo)
2. Update the poms
3. Regenerate client libraries and [plugin ruby framework](https://github.com/killbill/killbill-plugin-framework-ruby) if needed using the [java parser](https://github.com/killbill/killbill-java-parser)
4. Release all repos that were touched in the correct order

# Pom Updates
* Increment the artifact api version,and update the [parent pom](https://github.com/killbill/killbill-oss-parent) to correctly reflect the new api artifact
* Update various Kill Bill repo with the new parent pom

# Code regeneration

The [README](https://github.com/killbill/killbill-java-parser/blob/master/README.md) page of the java parser explains briefly how to use the tool. In addition, the repo that needs to be regenerated also have config files that can be used for the regeneration.

## killbill-plugin-framework-ruby and ruby plugins

There is a [config directory](https://github.com/killbill/killbill-plugin-framework-ruby/tree/master/gen_config) which explains how to re-generate the code. This directory has a config for both killbill-api and killbill-plugin-api. 

In addition to re-generating the models, one must also:
* Update killbill.rb to update the IMPORT_KILLBILL_APIS if needed
* Update the OSGI import/export mechanism in killbill:
    * [OSGIConfig](https://github.com/killbill/killbill-platform/blob/master/osgi/src/main/java/org/killbill/billing/osgi/config/OSGIConfig.java)
    * [pom.xml for jruby](https://github.com/killbill/killbill-platform/blob/master/osgi-bundles/bundles/jruby/pom.xml) 
* Then once the killbill-plugin-framework-ruby, all the plugins should be updated with the new base killbill-plugin-framework-ruby, retested and released

## Client API

Each client API should have a config file which is the input to the java parser, and code should bere-generated. As an example, for the [killbill-client-ruby](https://github.com/killbill/killbill-client-ruby), this is the [config](https://github.com/killbill/killbill-client-ruby/tree/master/gen_config)

# Release

Each repo that was modified should now see its artifact version increased, and all those new versions should appear in the [parent oss](https://github.com/killbill/killbill-oss-parent). Each of those should now be released starting from parent pom and down the list of dependency.

