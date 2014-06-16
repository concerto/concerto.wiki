Fields are assigned to positions which are assigned to templates.  Fields are subscribed to feeds.  

A template can be used by one or more screens.

Fields can be configured on a per-screen basis under `manage subscriptions`.  This page is an attempt to document all of the configurations possible for the system defined fields.

**marquee** specifies whether a scrolling marquee should be used for content in a Ticker field.  When this is used, the BaseShuffle shuffler should be used.  (If you want RSS content included in the scrolling marquee, you can use the concerto_manykinds plugin and add the Text kind to the Ticker field in the template you are using.)

**shuffler** specifies the shuffle algorithm to use for the fields content.  The default shuffle is a weighted shuffle, if no value is specified.  If a value is specified that does not correspond to an existing shuffle class, then it will fall back to the base shuffle.  Possible values are:
* BaseShuffle - a non-weighted, non-shuffled ordering of content.  Content will be sequentially displayed in the order in which it was added within each subscribed feed.
* WeightedShuffle (default) - content will be weighted (as specified in the subscriptions) and randomly shuffled. 

**transition** specifies the transition effect for the content. Possible values are:  
* slide 
* replace
* fade (default)

**time_format** specifies the date and time format for the Time field.  The default is the localized medium date and short time.  The format specifier characters can be found [here](http://docs.closure-library.googlecode.com/git/closure_goog_i18n_datetimeformat.js.source.html#line32)

```
 Symbol   Meaning                 Presentation        Example
 ------   -------                 ------------        -------
 G        era designator          (Text)              AD
 y#       year                    (Number)            1996
 Y*       year (week of year)     (Number)            1997
 u*       extended year           (Number)            4601
 M        month in year           (Text & Number)     July & 07
 d        day in month            (Number)            10
 h        hour in am/pm (1~12)    (Number)            12
 H        hour in day (0~23)      (Number)            0
 m        minute in hour          (Number)            30
 s        second in minute        (Number)            55
 S        fractional second       (Number)            978
 E        day of week             (Text)              Tuesday
 e*       day of week (local 1~7) (Number)            2
 D*       day in year             (Number)            189
 F*       day of week in month    (Number)            2 (2nd Wed in July)
 w*       week in year            (Number)            27
 W*       week in month           (Number)            2
 a        am/pm marker            (Text)              PM
 k        hour in day (1~24)      (Number)            24
 K        hour in am/pm (0~11)    (Number)            0
 z        time zone               (Text)              Pacific Standard Time
 Z        time zone (RFC 822)     (Number)            -0800
 v        time zone (generic)     (Text)              Pacific Time
 g*       Julian day              (Number)            2451334
 A*       milliseconds in day     (Number)            69540000
 '        escape for text         (Delimiter)         'Date='
 ''       single quote            (Literal)           'o''clock'
```
 * Items marked with '*' are not supported yet.
 * Items marked with '#' work different than java
 * The count of pattern letters determine the format (see next three points).
 * (Text): 4 or more, use full form, <4, use short or abbreviated form if it  exists. (e.g., "EEEE" produces "Monday", "EEE" produces "Mon")
 * (Number): the minimum number of digits. Shorter numbers are zero-padded to  this amount (e.g. if "m" produces "6", "mm" produces "06"). Year is handled  specially; that is, if the count of 'y' is 2, the Year will be truncated to  2 digits. (e.g., if "yyyy" produces "1997", "yy" produces "97".) Unlike other  fields, fractional seconds are padded on the right with zero.
 * (Text & Number): 3 or over, use text, otherwise use number. (e.g., "M"  produces "1", "MM" produces "01", "MMM" produces "Jan", and "MMMM" produces  "January".)
 * Any characters in the pattern that are not in the ranges of ['a'..'z'] and ['A'..'Z'] will be treated as quoted text. For instance, characters like ':', '.', ' ', '#' and '@' will appear in the resulting time text even they are not embraced within single quotes.

**url_parms** specifies any additional url parameters.  Currently this only applies to the concerto-remote-video content.  Do not include the leading parameter indicator of ? or & for the first parameter.  An example that indicates video should be sent at small/240p quality would be a value of `vq=small`.
