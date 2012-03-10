**Concerto** is an advertising and communications platform for sharing messages within communities.  As a digital signage platform, it allows people to create and promote events, news, and art on a variety of displays, including television screens of all shapes and sizes, screensavers, and web widgets.  Concerto differs from other digital signage platforms in its open and flexible moderation system that encourages many distinct groups of users and moderators to work together to create organic combinations of advertisements that others are likely to find interesting.

Concerto started as a digital signage network at Rensselaer Polytechnic Institute (RPI), where thousands of students, staff, and faculty alike got involved with creating and publicizing graphical and text advertisements for concerts, workshops, lectures, and many other events happening on campus.  It has since grown into an open source project deployed and used all around the world at schools, corporations, and stores.

As the Concerto Project grows and moves into its second major release, we seek to combine irresistible software design with a modular architecture for extending Concerto displays through powerful and creative plugins.  As a contributor to the project, you will have the chance to help us create the best open source advertising platform on the planet.

We're involved in 5 different codebases at the moment:

* [Concerto 2](https://github.com/concerto/concerto) (The cool next gen system)
* [Google TV Player](https://github.com/concerto/concerto_gtv) (An Android app for Google TV devices to act as Screens).
* Screensaver (A Windows screensaver to display graphical content on users's screens).
* [Concerto 1](https://github.com/concerto/concerto_v1) (The current production system everyone uses).
* Concerto Player - A customized Linux distro that displays Concerto automatically.


# Concerto 2

**Template Creation Wizard** 

_Difficulty_: Medium.  _Language_: RoR + JavaScript w/ jQuery. Currently users have to create an XML template descriptor manually and upload that with a template.  It would be really neat if users could just upload the graphic and drag-and-drop positions onto the Template.

**Graphical Content Creator**

_Difficulty_: Hard.  _Language_: RoR + JavaScript w/ jQuery.  This is not easy, but BrZ dreamt of it once.


# Google TV Player

**Native Content Rendering**

_Difficulty_: Medium.  _Language_: Java (Android SDK).  Instead of rendering all the content natively in the WebView browser, performance would likely improve if we used the native Java elements to render pieces of content we identified, like Concerto Graphic ->  Android Drawable (instead of HTML tag).

**Cross Device Support**

_Difficulty_: Easy.  _Language_: Java (Android SDK).  Concerto doesn't have to be limited to a TV, it could be displayed on a tablet (easily) or even a phone (with some work).

**Interactivity**

_Difficulty_: Medium.  _Language_: Java (Android SDK).  Unlike huge screens hanging on a wall, Android devices are largely interactive.  The Google TV app could become interactive to let you view more information about a piece of content, pause, advance, rewind content, etc.


# Concerto 1 #

_Note: Concerto 1 is like a legacy beast.  It works, but we don't ask many questions or look into it too deeply.  I'd suggest looking at Concerto 2 for the cool stuff.  ~Brian M_

**Alternative Authentication**

_Difficulty_: Medium.  _Language_: PHP.  We've heard reports that users would like LDAP or Google Account (Apps for Domain) login support.  Right now we only support CAS and a really junky. local user/password service.