# Content Type Plugins
Content in Concerto 2 is designed around a plugin model where additional types of content, supplementing the initial Graphics, Ticker Text, etc, can be added to the system via plugins. These plugins can define custom upload forms, views, and player display code to control the end-to-end flow working with a new type of content in Concerto 2.

## Upload Form
The content upload form in Concerto 2 is controller with a series of partials, letting you override specific components of the form or the entire form if necessary.  The default form is broken down into three partials: [top](https://github.com/concerto/concerto/blob/master/app/views/contents/_form_top.html.erb), [middle](https://github.com/concerto/concerto/blob/master/app/views/contents/_form_middle.html.erb), and [bottom](https://github.com/concerto/concerto/blob/master/app/views/contents/_form_bottom.html.erb).  Each of these partials is passed the FormBuilder as `form`, allowing you to use `form.text_field :name` and alike.  You can mix and match what pieces you want to override in a plugin.  As an example, the Graphic content type only defines a custom [top](https://github.com/concerto/concerto/blob/master/app/views/contents/graphic/_form_top.html.erb) which adds a file upload field, the rest of the form uses the default middle and bottom sections.  You can also replace the entire form with your own custom form if this 3 blocks don't provide suitable flexibility for your plugin.

### Top
The top form partial (`_form_top.html.erb`) is traditionally used to capture the most important part of the content, like the file being uploaded, ticker text entry, path to an RSS feed, etc.  The default form_top just captures a string for the data field.

### Middle
The middle form partial (`_form_middle.html.erb`) captures the generic metadata that applies to most content in Concerto 2.  Fields like the content name, duration, start time, end time, and feeds are all captured here.  To build your own middle form, you may find it useful to pull in some of the the partials used to render the individual fields that have advanced markup or JavaScript.  The [form_elements](https://github.com/concerto/concerto/tree/master/app/views/contents/form_elements) directory contains partials to render the start and end date blocks, duration slider, and feed selector elements.

### Bottom
By default, the bottom form partial (`_form_bottom.html.erb`) provide a simple submit button, nothing too fancy here.  If you create your own bottom, please be sure to add a submit button somewhere on the page for folks to upload their content.

### Complete Customization
If you would not like to use the 3 form block approach that the default content types use, you're welcome to define your own full form creating a `_form_full.html.erb` partial.  If a content type has a full_form it will render this file instead of the 3 blocks.  Note, a full form is responsible for displaying error messages if the content cannot be saved.