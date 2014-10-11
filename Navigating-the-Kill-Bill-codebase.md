It can be quite daunting to start poking around the Kill Bill codebase, as the code is scattered in various repos. Here is a primer on how to get started.

### Core system

* https://github.com/killbill/killbill-api: Java APIs, used when embedding Kill Bill, by the REST API layer as well as by plugins, which need to interact with the core system,
* https://github.com/killbill/killbill-plugin-api: Java Plugin APIs, which need to be implemented by plugin developers.
* https://github.com/killbill/killbill-commons: similar in concept to Apache Commons, repository of useable components. You could use these in your projects even outside of the Kill Bill environment.
* https://github.com/killbill/killbill-platform: underlying Kill Bill platform, contains code unrelated to billing and payments, such as setting up the lifecycle, the OSGI environment, the container bridge, logging, etc.
* https://github.com/killbill/killbill: the Kill Bill library, containing the core of the system. It is divided in submodules, each one of them being independent (own APIs, own set of tables, etc.) and interacting with other modules either via Java APIs or Bus events.

The following blog posts can help provide more context on the Kill Bill architecture:

* http://thekillbillstory.wordpress.com/2014/01/10/kill-bill-billing-system-architecture/
* http://thekillbillstory.wordpress.com/2014/01/11/kill-bill-plugins-architecture/
* http://thekillbillstory.wordpress.com/2013/07/11/persistent-bus-in-kill-bill/


### Ecosystem