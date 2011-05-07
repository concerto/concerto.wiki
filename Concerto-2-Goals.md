#Concerto 2 Goals
## In The Beginning
In the first version of Concerto, we sought to create a basic digital signage system that fit the needs of communicating information and events at RPI.
It generally fulfilled the goals of:
* Promoting distributed moderation and distribution of content
* Allowing anyone in the community of users to quickly and easily submit graphic/text content

and over time evolved to have some shortcomings, chief among them:
* Difficulty in administering content from RSS feeds and other external sources

It also omitted some things users might expect in a digital signage system. Some of those were omissions due to time and priority constraints. But some other omissions are as important as the affirmative design decisions as they make Concerto the kind of system it is, and not a web-enabled rewrite of Scala. Key among those omissions were:
* Video support. This was not (and probably still isn't) an important feature for RPI. The situations in which many of the screens are deployed do not lend themselves to displaying more than a few seconds of video, if any at all. However, massive user demand for video has led many of us to view this no longer as a strategic omission, but one made for time and convenience in Concerto 1.

## Bravo Chicken
In order to enhance those things at which Concerto really shined, and to address its shortcomings, Concerto 2 seeks to fulfill the a number of key goals and address a number of proposed improvements to Concerto 1. Those goals, listed below, all have consequences. Each design and implementation choice we make has real consequences. And that's not a bad thing. With clear objectives to guide us, arguments can be resolved and decisions can be made by going back to these goals. If a choice we're making or something we're doing doesn't satisfy one of our key goals in some way, then it should be reconsidered or a new goal should be added. 

Goals

Strategic Omissions ("This behavior is by design")