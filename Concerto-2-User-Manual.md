**Welcome to the User Manual for Concerto 2.**

Concerto 2 is a relatively mature digital signage system, with a Content Management System written in Ruby on Rails which can run on Linux (or, if you're really motivated, OS/X) and a player -- either a dedicated player, or just a web browser on a small PC.

The player, which attaches to a TV 'signboard' and displays the information to your constituents, is a garden-variety HTML web browser, configured in kiosk mode, and running on lightweight hardware, pointed at the server during configuration.  The player is non-interactive; the machine it's on is expected not to have a keyboard or mouse/touchscreen attached.  Which browser, and which OS, you pick may impose some constraints on what you can display -- in particular, you can run Raspberry Pi 3's as players, though you may have performance problems with things like video playback; opinions vary, and so may your mileage.

There is also a dedicated Concerto Player FIXME the current status of which I'm not clear about.

(The CMS Server does not run on any version of Windows at this time, and you should probably not expect it to.  Players, on the other hand, can run on Windows, Linux, or, really, anything that has the proper web browser.)

Inside this manual, we'll give you the 5,000ft view of how Concerto works, and how you set it up.  There are a number of ways to do that, but we'll suggest the easiest one for your first attempt, in the service of getting you from zero to signage with the smallest amount of hassle.

_Until I take this line off the front page of the manual, this is a work in progress; please don't link to interior pages of the manual until then.  Thanks._

## Table of Contents

* [[Overview]]
* [[Prerequisites]]
* [[Server Setup]]
* [[Server Installation]]
* [[Player Setup and Installation]]
* [[Initial Testing]]
* [[Initial Configuration]]
* [[Regular Operations]]