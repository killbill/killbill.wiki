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
  * New Plugin API Wiring
    * Add the Guice binding in the component module
    * Make sure it is injected at the right place (where it needs to be used)
  * Plug the new plugin API into the catalog code (Modify the code to now call that API where it makes sense)
  * Decide/Implement mechanism to use if there are multiple plugins of that type registered
* **Ruby Side**:
  * Enhance the [ruby framework](https://github.com/killbill/killbill-plugin-framework-ruby)
  * Create a a ruby test plugin to verify that actually works
* **Tests**:
  * [Beatrix tests](https://github.com/killbill/killbill/tree/master/beatrix/src/test/java/org/killbill/billing/beatrix/integration): Add a new `Beatrix` test that will test that API (and verify the plumbing is correct as well)
  * Write an [integration test](https://github.com/killbill/killbill-integration-tests) that will use the ruby test plugin


# Gory Details

Let's assume we are trying to add new plugin api called `Foo`, in a Kill Bill module called `Bar`. 
In the Case of the `PaymentPluginApi`, `Foo` = `Payment`, and the module `Bar` = [`payment`](https://github.com/killbill/killbill/tree/master/payment)

## Platform Changes

The OSGI magic to register new plugins of a given type occurs in [`KillbillActivator`](https://github.com/killbill/killbill-platform/blob/master/osgi/src/main/java/org/killbill/billing/osgi/KillbillActivator.java):

The following would need to be added in the `KillbillActivator`
```
 @Inject(optional = true)
    public void addFooPluginApiOSGIServiceRegistration(final OSGIServiceRegistration<FooPluginApi> fooProviderPluginRegistry) {
        allRegistrationHandlers.add(fooProviderPluginRegistry);
    }
```
 
Also in addition to that there is java platform piece of code that needs to be written to support ruby plugins:

1. In [`JRubyActivator`](https://github.com/killbill/killbill-platform/blob/master/osgi-bundles/bundles/jruby/src/main/java/org/killbill/billing/osgi/bundles/jruby/JRubyActivator.java), define new `KILLBILL_PLUGIN_JFOO = "Killbill::Plugin::Api::FooPluginApi"`, and modify `startWithContextClassLoader` to add support for `Foo`
2. Create new class `JRubyFooPlugin`
3. Add Guice binding where necessary


## Kill Bill Core Changes

This section is a bit harder to describe as it depends on the plugin type, and what the code expects to do with that plugin API. But the main pieces are:

1. Create a new `DefaultFooProviderPluginRegistryProvider implements Provider<OSGIServiceRegistration<FooPluginApi>>`
2. Create new `DefaultFooProviderPluginRegistry implements OSGIServiceRegistration<FooPluginApi>`
3. Add Guice bindings in the module for `DefaultBarModule`
4. Inject the new registry `OSGIServiceRegistration<FooPluginApi>` where it is needed, that is at the place where the current code will need to interact with that new `FooPluginApi` (See example in `InvoicePluginDispatcher` for `InvoicePluginApi`)
5. Define the mechanism to decide what happens when there are multiple plugins registered for that api. The code could walk through all plugins (ordering, aggregation or stop at first one that replies, ...), use some property or other mechanism to pick a specific plugin. For instance:
  * PaymentPluginApi : The Payment code will use the PaymentMethod associated the payment call to decide how to route to the correct plugin
  * InvoicePluginApi : The Invoice code will loop through all plugins and aggregate the results
6. Potentially add some `NoOpFooProviderPluginProvider` and `NoOpFooPluginApi` if Kill Bill needs to ship with an embedded default plugin by default, or if those are needed for tests

## Beatrix Tests

Take a look at [TestWithTaxItems](https://github.com/killbill/killbill/blob/master/beatrix/src/test/java/org/killbill/billing/beatrix/integration/TestWithTaxItems.java) which tests the `InvoicePluginApi`

## Ruby Framework

1. A new class `foo.rb` must be defined similar to [`invoice.rb`](https://github.com/killbill/killbill-plugin-framework-ruby/blob/master/lib/killbill/invoice.rb) for the `InvoicePluginApi` and add 'require' in `killbill.rb`
2. Regenerate the auto-generated plugin classes using the [generator](https://github.com/killbill/killbill-java-parser) 
