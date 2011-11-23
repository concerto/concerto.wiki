The Concerto Frontend is the software that does the actual display of content on screens, in a traditional "digital signage" format. It is a web-based client to Concerto, using HTML and javascript to render and rotate through content at various intervals.

# Requirements

* The Frontend must be compatible with the latest versions of popular browsers, so that is possible for a user to deploy an ad-hoc screen by navigating to a page and opening a full-screen browser. In addition, it will need to work with the browser distributed with the [[Concerto Player Software]]
* The Frontend must be able to render any number and arrangement of fields as described by the template.

# Technology

The Concerto Frontend will use HTML and Javascript to render content.

Use of third-party libraries will likely be critical to developing the Frontend. Some ideas to consider:

* JQuery (which was used by Concerto v1)
* Google's Closure

# Application Interface Proposal

_Still a rough idea, let's see if we can't flesh this out a little more._

To avoid cluttering admin panel code areas, the interface can be implemented in a dedicated Frontend controller. Normal operation would consist of the following steps:

1. Screen requests /frontend. The result is the generic Frontend application. Once loaded, the Screen will never navigate away from this page.
2. The Frontend application makes a request to /frontend/config, passing along identification/credentials, to get data about the screen, including template background and style info, and field arrangement and types. This request will recur periodically to make sure that any changes to the screen are reflected in a timely manner. 
3. For each field, the Frontend application makes a request to /frontend/timeline, sending information about the field. The response will consist of a sequence of content (as determined by the appropriate sorting algorithms) and the duration for which each piece of content is to be displayed. When any field is almost at the end of its timeline, it will request a new timeline. If the server is not reachable, however, the old timeline may simply be repeated.

***

* I'm fairly not sure I'm a fan of downloading the timeline client side, or even relying on an exposed timeline by default because it forces any content ordering algorithm to operate on the entire set of available content and has consequences for moderation and expiration.  I like next_content better, or something less stateful, where we can build a historical timeline client-side for offline / rewind purposes. ~BAM

* Maybe we can do this RESTfully by using URLs like /frontend (handles auth/ident/bootstrap only), then to /frontend/<screen_id>/config, /frontend/<screen_id>/fields/<field_id>/next_content. ~BAM