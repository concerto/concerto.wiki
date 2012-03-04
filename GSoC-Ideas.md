Welcome to Concerto.  If we get around to it, we'll write a quick summary of Concerto and why you should get involved here.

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