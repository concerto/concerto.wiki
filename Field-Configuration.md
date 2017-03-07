Fields are assigned to positions which are assigned to templates.  Fields are subscribed to feeds.  

A template can be used by one or more screens.

Fields can be configured on a per-screen basis under `manage subscriptions`.  This page is an attempt to document all of the configurations possible for the system defined fields.

**marquee** specifies whether a scrolling marquee should be used for content in a Ticker field.  When this is used, the BaseShuffle shuffler should be used.  (If you want RSS content included in the scrolling marquee, you can use the concerto_manykinds plugin and add the Text kind to the Ticker field in the template you are using.)

**shuffler** specifies the shuffle algorithm to use for the fields content.  The default shuffle is a weighted shuffle, if no value is specified.  If a value is specified that does not correspond to an existing shuffle class, then it will fall back to the base shuffle.  Possible values are:
* BaseShuffle - a non-weighted, non-shuffled ordering of content.  Content will be sequentially displayed in the order in which it was added within each subscribed feed.
* WeightedShuffle (default) - content will be weighted (as specified in the subscriptions) and randomly shuffled. 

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

**repeat_content** specifies whether or not the frontend should attempt to reload content if it is the same as what is currently displayed.  The default value, if not specified, is "Suppress".  To enable the frontend to reload the same piece of content (as opposed to just leaving it on the screen for another duration) set this value to "Reload".

**time_format** specifies the date and time format for the Time field.  The format specifier characters can be found [here](http://momentjs.com/docs/#/displaying/format/)

Its worth noting that the formatting string can include non-formatting elements that are escaped using square brackets [].  This allows you to define custom CSS formatting, line breaks, etc such as the following:

`[<div class=clientTime-date>]DD/MM[</div><div class=clientTime-time>]HH:mm[</div>]`

You can then define custom CSS attributes in your template's CSS file or use any other in-line formatting that is desired.

**url_parms** specifies any additional url parameters.  Currently this only applies to the concerto-remote-video content.  Do not include the leading parameter indicator of ? or & for the first parameter.  An example that indicates video should be sent at small/240p quality would be a value of `vq=small`.
