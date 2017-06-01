Fields are assigned to positions which are assigned to templates.  Fields are subscribed to feeds.  

A template can be used by one or more screens.

Fields can be configured on a per-screen basis under `manage subscriptions`.  This page is an attempt to document all of the configurations possible for the system defined fields.

**shuffler** specifies the shuffle algorithm to use for the fields content.  The default shuffle is a weighted shuffle, if no value is specified.  If a value is specified that does not correspond to an existing shuffle class, then it will fall back to the base shuffle.  Possible values are:
* BaseShuffle - a non-weighted, non-shuffled ordering of content.  Content will be sequentially displayed in the order in which it was added within each subscribed feed.
* WeightedShuffle (default) - content will be weighted (as specified in the subscriptions) and randomly shuffled. 
* PriorityShuffle  - is a "strict priority" shuffler where content is shown prioritized. The content weight is used as the priority, so a feed with higher weight will be shown exclusively over feeds of lower weights (priorities). 

The use for PriorityShuffle means that even if a single item exists on a higher priority feed, then this item will be shown exclusively for the field. It was designed to be used for temporary announcements for example taking over a certain field without having to un-schedule other content. If two or more feeds have the same priority, the content of all of those feeds will be shown randomly just like WeightedShuffle does.  For example, a single field can have three feeds, one with weight 5 (lets call the feed "breaking announcements"), one with 3 ("Regular content") and one with 1 ("Filler feed"). If any content is added (and scheduled to be displayed) for the "Breaking Announcements" feed, only those items will display. The moment those items are no longer scheduled, then the "Regular content" is shown.. and if no content is scheduled there, only then will the "Filler feed" be shown.

PriorityShuffle can be used, together with the [Concerto Content Scheduling](https://github.com/concerto-addons/concerto_content_scheduling) plugin to, for example, show ONLY the cafeteria's menu during lunch-time (By putting the lunch menu on a higher weight feed) and then resume to regular content at other times.

**disable_text_autosize** if set to 1 (checked) then autosizing will not occur on text/ticker content for the field.  See also max_text_autosize.

**entry_transition** and **exit_transition** specify the transition effect for the content. Animations included from Polymer's [neon-animation component](https://github.com/PolymerElements/neon-animation#included-animations). Possible values are:  
* fade-in-animation 
* fade-out-animation 
* scale-down-animation 
* scale-up-animation 
* slide-down-animation 
* slide-up-animation 
* slide-left-animation 
* slide-right-animation 
* slide-from-left-animation 
* slide-from-right-animation 
* replace (default)
* transform-animation (synonymous with 'replace')

**max_text_autosize** the maximum font size in pixels that the font is allowed to grow to when autosizing for text/ticker fields.  This is an integer value.  The default is 200.  See also disable_text_autosize.

**repeat_content** specifies whether or not the frontend should attempt to reload content if it is the same as what is currently displayed.  The default value, if not specified, is "Suppress".  To enable the frontend to reload the same piece of content (as opposed to just leaving it on the screen for another duration) set this value to "Reload".

**time_format** specifies the date and time format for the Time field.  The format specifier characters can be found [here](http://momentjs.com/docs/#/displaying/format/). We don't recommend displaying the "seconds" part of the Time field (any field with s or S) since its not updated on a per-second interval and will jump every 10-15 seconds.

Its worth noting that the formatting string can include non-formatting elements that are escaped using square brackets [].  This allows you to define custom CSS formatting, line breaks, etc such as the following:

`[<div class=clientTime-date>]DD/MM[</div><div class=clientTime-time>]HH:mm[</div>]`

You can then define custom CSS attributes in your template's CSS file or use any other in-line formatting that is desired.

**url_parms** specifies any additional url parameters.  Currently this only applies to the concerto-remote-video content.  Do not include the leading parameter indicator of ? or & for the first parameter.  An example that indicates video should be sent at small/240p quality would be a value of `vq=small`.
