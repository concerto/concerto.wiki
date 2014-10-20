This page contains topics to be discussed at the next Concerto Google+ Hangout.

## Open Pull Requests
_Someday, kench@ will write a tool to generate the following section._

|Repository|Request ID|Description|Requester|Days Open|
|---|---|---|---|---|
|[concerto](https://github.com/concerto/concerto)|1107|[expose main frontend css path](https://github.com/concerto/concerto/pull/1107)|[simplysoft](https://github.com/simplysoft)|22|


## Meeting Topics

### 10/21/2014

* _Release Sign Off Test Plan_ - How can we reduce the number of bugs shipped in a release by testing candidates before slapping on a tag and releasing it?  We've seen some [embarassing](https://github.com/concerto/concerto/issues/1134) bugs that have been shipped out in a release and **having a documented (AKA, it's in this wiki) test plan** that we follow **before cutting a release** would help reduce the number of issues that have come up.

### 9/16/2014

* _ADT-1_ - kench@ received a surprise package with an [ADT-1](http://developer.android.com/preview/tv/adt-1/index.html) from Google.  A weekend porting adventure led to a non-functional Concerto TV application (black screen).  He doesn't have bandwidth to fix this.  In addition, it would be nice to have a fully functional Concerto TV application that permits users to browse content.  This could be an RCOS project with significant impact.  If Android TV becomes a _de facto_ standard for "smart televisions", we've lowered the barrier to entry significantly.  **Open Questions:** Who wants to pick up Concerto for Android TV?  Who should kench@ ship the ADT-1 to?
* _Pull Request 1107_ - has been open for 22 days.  This needs to be picked up.  **Open Questions:** Who will review this?  How does it look?
* _Frontend 2.0_ - bamnet@ has provided a [preview](https://bamnet.github.io/concerto-frontend/#baseURL=http://websrv5.brispace.net:20080&screenId=2) of the [FE2.0 codebase](https://github.com/bamnet/concerto-frontend).  Do send feedback.
* _Rails 4 Migration_ - Our [Rails 4 branch](https://github.com/concerto/concerto/issues/1116) has 17 tracked test failures.  **Open Questions:** What's our strategy for tacking this?  Do we need to split out test cases to developers to fix?  Who wants to fix it?

### 9/2/2014
* _Frontend JS Rewrite_ - kench@ is waiting for the new Frontend JS code to be checked in.  What's the status?
* _Concerto for Chromecast_ - Concerto for Chromecast requires all device-side assets to be served from one central URL.  What's our plan for hosting this?  [kench@](https://github.com/kench) feels that the hosting approach we use for https://dl.concerto-signage.org (bamnet@ VPS generating GCS links, SPOF, no edge delivery) isn't appropriate here.  He strongly believes in using a CDN to serve these static assets for the best performance and reliability for users.
* _Charter for concerto-hardware_ - What is the charter of the concerto-hardware plugin?  We have a request for generic tasks for players.  Does it belong in concerto-hardware?  Is it out of scope?  What is our roadmap for deeper player hardware control?
* _Charter for Concerto documentation_ - What are our goals for the in-app Concerto help pages?  How do we prevent scope creep when it comes to providing user documentation?  Can we supplement this with instructional videos and deployment guides?
* _Test suite for frontend JS_ - Should we invest in automated testing for our frontend code?  Issues like [this](https://github.com/concerto/concerto/issues/1114) could be caught with testing?  If yes, what should we be using with Travis?  [Jasmine](http://jasmine.github.io/2.0/introduction.html) and [Sauce Labs](https://saucelabs.com/opensauce) sound like reasonable things to use.