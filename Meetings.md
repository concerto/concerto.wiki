https://plus.google.com/hangouts/extras/talk.google.com/concerto-dev _or_ #concerto-dev on freenode (if the hangout doesn't work).

2011-12-04
----------
4:00 PM EST

August has been having some technical discussions on the plugin architecture and the screen frontend.

Brian M has been doing much of the same as August, with some additional work on the Google TV front.

Brian Z was busy with Thanksgiving, but has picked up the Browse Content torch and is leading efforts on that front.  He'll have some exciting changes soon.  He also posted a blog about our use of Github.

Haris is a bit tired, perhaps hungover.  He's been swamped with work, but will be starting the Wiki page to discuss the screen JS by this Wednesday.

Kenley is busy with finals.

Kyle is working in the kiosk but is running into a roadblock because it is locked in the server closet in Troy and Kyle is in New Hampshire.

Zach is working on graduating, but as he wraps that up he'll focus on the user/group membership.  The screensaver's on his radar, which is good because it's off of Brian M's.

We're going to try meeting weekly instead of bi-weekly, so we'll chat next Sunday as well.

2011-11-20
----------
4:00 PM EST

August is pushing through workflow and requirement identification, similar to the path he was on a few weeks ago.  He spent much time working on the screen end of things, discussing content time lining and screen event scheduling.

* Special timed events, like EMS and template rotation, are going to be handled via plugins instead of being core functionality.  The thought being that these are exceptions to everyday use cases, and developing a UI to facilite these generic actions will be really confusing to people.  A strong plugin system should make things very transparent  (i.e. tell you the EMS system is active, how it's configured) and give you controls to change them (i.e. registering the template rotation form on the screen#edit page).
* Content will be shuffled on the server, and again will be something that can be changed with different modules.  A sample interface would might take an array of subscriptions and return an array of content (or something like that).  We'll likely start with a port of Concerto 1's quantity weighting (vs the earlier frequency weighting).  Server-side shuffling makes it easier to introduce additional sorting types, and lets us implement it much more consistently across devices (i.e screensaver).

Brian M is carrying the authorization torch, flushing out more of the system-wide authorization and sample implementations.  Progress is being tracked [here](https://github.com/concerto/concerto/wiki/Auth-Implementation).  This should be done in two weeks.

Brian Z has been leading the wireframe effort, holding hangouts with approximately everyone to review designs and get others involved in the process.  He's revisited the browse content system and is pretty comfortable with it, but has started the requirement documentation to help get everyone on the same page with what Concerto 1 will do for users.

* BrZ's going to work to finish up a first pass requirements over the next few days, at which point BAM will integrate them into GitHub Issues.
* He (BrZ) will also be blogging about some of the content/feed requirements that we've agreed upon for approximately ever.

Haris has been working on lots of wireframes, and doing some exciting stuff with content moderation.  He's cooking up a 'Trusted Submitter' system that would bubble content from frequently approved users to the top of a moderation list for faster approval under the premise that they know what they're doing and are more likely to follow the rules.  Not so much progress on screen.js to report, but he's going to start brainstorming.

Kenley is exploring hardware for Con Moto, and Zach has taken ownership of the Concerto Screensaver project.  Good luck to both :-P


2011-11-06
----------
4:00 PM EST

I recognize this is more verbose than BrZ's [three questions](https://groups.google.com/d/msg/concerto-dev/dfwhOAolKM4/HuAGf4qLPt0J), but it's been a while since we've all spoken about Concerto so I think it would be beneficial to get everyone up to speed / on the same page.  Feel free to veto me if you feel otherwise.

**Agenda** (add stuff plz!)

* Current Progress of V2 WebApp (Concerto 2 Panel)
  - Architecture
  - "V1" implementation
  - Authentication / Authorization
  - APIs / Extendability
  - Screen / JS / Displays
* Next Steps for V2 WebApp (Concerto 2 Panel)
  - Implementation++
  - UX development
      - Conceptual design: Browse Content, Moderation, Screen Subscriptions
      - Implementation of CRUD forms, mini screen mechanism
  - Screen / JS / Displays
  - Authentication? / Authorization?
  - ^^ add dates + times + steps + milestones to above categories
* Hardware / Player / Clients
  - Client Player
  - Con Moto con Kenley
  - Google TV App
* Misc
  - Concerto Signage site
      - Concerto Blog: Concerto 2 UX series, other authors
  - How to track our work (Lighthouse vs Github)
  - If Brian hasn't mentioned it, please write **tests** so we can keep your code working.
* Pick next meeting date / time / frequency.
  - How do we structure future meetups?
      - Proposal: first 15 minutes for check-in on current and completed work (BrZ's three questions), then remaining time for coordination and planning for upcoming work