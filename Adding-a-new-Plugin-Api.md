# Overview

## Scope

Kill Bill already supports multiple [plugin apis](https://github.com/killbill/killbill-plugin-api), whose goal is to customize the system or interact with third party systems. However, with more and more users adopting Kill Bill and more and more use cases we see the needs to add more of these hooks into the system.

The purpose of that doc is to *help with the engineering effort* required to add a new plugin api, and is not an exact exhaustive list of recipes to apply.

## Overview of the Changes

The following areas have to be considered when adding a new plugin api:

* **Plugin Apis**: Add the new maven module into the repo [plugin apis](https://github.com/killbill/killbill-plugin-api) to match that new api, and define all the abstractions, apis below that module (similar to what has already been done with the other apis)
* **[Kill Bill platform](https://github.com/killbill/killbill-platform) changes**:
  * Modify the OSGI magic to auto-detect register plugins of that new type when they are discovered
  * Add JRuby support
* **[Kill Bill Core](https://github.com/killbill/killbill) changes**:
  * Define new `OSGIServiceRegistration` for that type of plugin
  * Add the Guice binding in the component module
  * Make sure it is injected at the right place (where it needs to be used)
  * Modify the code to now call that API where it makes sense
  * Decide on the mechanism to use if there are multiple plugins of that type registered
* **Ruby Side**:
  * Enhance the [ruby framework](https://github.com/killbill/killbill-plugin-framework-ruby)
  * Create a a ruby test plugin to verify that actually works
* **Tests**:
  * [Beatrix tests](https://github.com/killbill/killbill/tree/master/beatrix/src/test/java/org/killbill/billing/beatrix/integration): Add a new `Beatrix` test that will test that API (and verify the plumbing is correct as well)
  * Write an [integration test](https://github.com/killbill/killbill-integration-tests) that will use the ruby test plugin




 
