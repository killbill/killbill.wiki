# Overview

It would very convenient to make backward compatible api changes to a given 'stable' Kill Bill version (e.g 0.18.x), but in order to do that we need to understand what is the impact on existing plugins (that were build prior such api change). This document tracks some investigation made to answers this question.

# Kill Bill API Changes

## Exporting a New Api Class

At the time of this writing the `OverdueApi` is not exported to plugins -- but [it should](https://github.com/killbill/killbill-api/issues/30).

In this experiment i modified `killbill-platform` to export `OverdueApi`, and checked what was happening:

Starting any of our ruby plugin **would not work**.

```
caused by: org.jruby.exceptions.RaiseException: (NameError) uninitialized constant Killbill::Plugin::Api::OverdueApi
	at RUBY.load_missing_constant(/var/tmp/bundles2/plugins/ruby/killbill-stripe/4.1.0/ROOT/gems/gems/activesupport-4.1.16/lib/active_support/dependencies.rb:520)
	at RUBY.const_missing(/var/tmp/bundles2/plugins/ruby/killbill-stripe/4.1.0/ROOT/gems/gems/activesupport-4.1.16/lib/active_support/dependencies.rb:180)
	at org.jruby.RubyModule.const_get(org/jruby/RubyModule.java:2648)
	at RUBY.to_class(/var/tmp/bundles2/plugins/ruby/killbill-stripe/4.1.0/ROOT/gems/gems/killbill-8.3.0/lib/killbill.rb:12)
	at org.jruby.RubyArray.each(org/jruby/RubyArray.java:1613)
	at org.jruby.RubyEnumerable.inject(org/jruby/RubyEnumerable.java:866)
	at RUBY.to_class(/var/tmp/bundles2/plugins/ruby/killbill-stripe/4.1.0/ROOT/gems/gems/killbill-8.3.0/lib/killbill.rb:11)
	at
```


## Adding a New Api Method On a `KillbillApi`

All the `KillbillApi` files are creating through Guice AOP proxy (in order to intercept the calls and verify permissions). We will run 2 experiments

### Api File **not used** by the plugin

In this experiment, i added a new method in the `Entitlement` class and started a a ruby payment plugin (e.g `stripe`), and verified the plugin loads fine and and work as expected.

### Api File **is used** by the plugin

In this experiment, i added a new method in the the `PaymentApi` class, and verified that plugin loads fine and and work as expected. In addition, i made sure, such plugin calls a method from that api (e.g `getPayment()`), and that such call works as expected.

The test has been run both using a ruby plugin (`stripe`) and a java plugin (`adyen`).

## Adding a New Api Method On a **non** `KillbillApi`

Some of our apis are embedded in our objects (e.g `Entitlement`). Such implementation are not created through Guice (and not using AOP) but instead are regular POJO, so it is important to validate those cases as well.

### Api File **not used** by the plugin

Skipped: (see next case)

### Api File **is used** by the plugin

In this experiment, i verified that adding a method on the `Entitlement` api, would not prevent the plugin to first retrieve `Entitlement` objects and second make api calls on this object.

I ran the experiment using the adyen plugin. I also tried using stripe plugin but could not complete it because of this [issues](https://github.com/killbill/killbill-plugin-framework-ruby/issues/60)

# Conclusion

It seems like adding **new api methods** to either our `KillbillApi` objects or other api interface is well handled by plugins, in the sense they keep working as expected without having to be regenerated. Of course such new apis are not available to the plugins until they get rebuild.


