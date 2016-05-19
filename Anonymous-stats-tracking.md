The Kill Bill platform reports anonymous data on startup to Google Analytics.

The core development team is interested in:

* Java vendor and version (we've caught some [jdk](https://github.com/killbill/killbill/commit/e0487737ad2f7bb0fc79997e9c10cf2b2d361ec1) bugs in the past)
* Deployment environment, such as the OS and Servlet container used (helps us update our documentation)
* Kill Bill version (helps us decide our EOL policy)

Data is anonymous and not shared with any third-party. No financial data is collected (the code can be found [here](https://github.com/killbill/killbill-platform/blob/master/server/src/main/java/org/killbill/billing/server/updatechecker/Tracker.java)).

To disable tracking, specify `org.killbill.server.updateCheck.skip=true`.

We are relying on this data to help us focus our development efforts. If your environment prevents you from sharing this automatically, but would like to help, please reach out to the [mailing-list](https://groups.google.com/forum/#!forum/killbilling-users) instead and describe your deployment. Thanks in advance!