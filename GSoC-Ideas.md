**[Concerto](http://concerto-signage.org)** is an advertising and communications platform for sharing messages within communities.  As a digital signage platform, it allows people to create and promote events, news, and art on a variety of displays, including television screens of all shapes and sizes, screensavers, and web widgets.  Concerto differs from other digital signage platforms in its open and flexible moderation system that encourages many distinct groups of users and moderators to work together to create organic combinations of advertisements that others are likely to find interesting.

Concerto started as a digital signage network at Rensselaer Polytechnic Institute (RPI), where thousands of students, staff, and faculty alike got involved with creating and publicizing graphical and text advertisements for concerts, workshops, lectures, and many other events happening on campus.  It has since grown into an open source project deployed and used all around the world at schools, corporations, and stores.

As the Concerto Project grows and moves into its second major release, we seek to combine irresistible software design with a modular architecture for extending Concerto displays through powerful and creative plugins.  As a contributor to the project, you will have the chance to help us create the best open source advertising platform on the planet.

We're involved in 5 different codebases at the moment:

* [Concerto 2](https://github.com/concerto/concerto) (The cool next gen system)
* [Google TV Player](https://github.com/concerto/concerto_gtv) (An Android app for Google TV devices to act as Screens).
* Screensaver (A Windows screensaver to display graphical content on users's screens).
* [Concerto 1](https://github.com/concerto/concerto_v1) (The current production system everyone uses).
* Concerto Player - A customized Linux distro that displays Concerto automatically.


# Concerto 2

**Easy Content Creator**

_Difficulty_: Hard.  _Language_: Ruby on Rails (RoR) + JavaScript w/ jQuery.  With the first version of the software, users often used desktop software (Adobe Photoshop, Illustrator, and InDesign; Powerpoint) to create graphical flyers to upload to Concerto as advertisements.  But they often asked for easier ways to create content for the platform.  What if we could build a content creator that would allow them to create advertisements without ever leaving the browser?  Perhaps we could develop a simple drag-and-drop interface that would support image uploads and save to common upload formats.  Users could even save their works of art as templates and reuse them later.


**Template Creation Wizard** 

_Difficulty_: Medium.  _Language_: RoR + JavaScript w/ jQuery. Currently users have to create an XML template descriptor manually and upload that with a template.  It would be really neat if users could just upload the graphic and drag-and-drop positions onto the Template.  This could potentially work similarly to the Easy Content Creator above, just with fewer requirements since templates are basically image backgrounds with one or several fields drawn over the top to define where and how content can be displayed.


**Plugins!**

_Difficulty_: Easy to Hard, depending on the use case.  _Language_: RoR + JavaScript w/ jQuery. Concerto 2 will support a modular plugin architecture intended to allow developers to extend what gets displayed on Concerto screens and how in novel and powerful ways.  If you could create the most impactful broadcast medium in the world - a 21st century interactive billboard - how would it work?  This would involve proposing one or more plugins, fleshing out the requirements, and building them to work with the architecture.  Some common themes might include social media integration (displaying Google Plus, Facebook, Twitter, and other feeds on the screens dynamically), novel user interactivity (touch, gestures, NFC in smartphones to "save" something on a display for later), and distinct ways of displaying certain types of information (for instance, how should date-based events be displayed across the current week for readability and to make them most accessible to people looking at screens?).  The sky's the limit here.


**Hardware Integrations**

_Difficulty_: Medium to Hard.  Concerto operates with different types of display hardware: flat panel television screens, monitors, and small form factor PCs.  For accessibility by people who own and operate these hardware displays, integration of core functions into the Concerto 2 Web Panel is key.  Concerto PCs run Concerto Player software, a lightweight, Linux-based operating system distribution that allows the devices to drive the display of the Concerto frontend interface.  Part of this work may include the incorporation of hardware controls and remote management functions directly into the Concerto 2 Panel to enable auto-on, system reboots, and diagnostic reporting from within the browser.


# Google TV Player

**Native Content Rendering**

_Difficulty_: Medium.  _Language_: Java (Android SDK).  Instead of rendering all the content natively in the WebView browser, performance would likely improve if we used the native Java elements to render pieces of content we identified, like Concerto Graphic ->  Android Drawable (instead of HTML tag).

**Cross Device Support / Responsive Design**

_Difficulty_: Easy.  _Language_: Java (Android SDK).  Concerto doesn't have to be limited to a TV, it could be displayed on a tablet (easily) or even a phone (with some work).

**Interactivity**

_Difficulty_: Medium.  _Language_: Java (Android SDK).  Unlike huge screens hanging on a wall, Android devices are largely interactive.  The Google TV app could become interactive to let you view more information about a piece of content, pause, advance, rewind content, etc.


# Concerto 1 #

_Note: Concerto 1 is like a legacy beast.  It works, but we don't ask many questions or look into it too deeply.  I'd suggest looking at Concerto 2 for the cool stuff.  ~Brian M_

**Alternative Authentication**

_Difficulty_: Medium.  _Language_: PHP.  We've heard reports that users would like LDAP or Google Account (Apps for Domain) login support.  Right now we only support CAS and a really junky. local user/password service.