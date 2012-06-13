To make sure that Concerto is both flexible and uncluttered, some functionality not directly related to the general case of putting content on screens will be relegated to plugins. "Plugin" is a pretty broad term, but for us really does mean any piece of code or content that extends Concerto's functionality.

# Plugin Types
While plugins will likely all be distributed as Rails engines encapsulated in Ruby Gems, they differ in how they plug-in to Concerto

## Content-Type Plugins
These plugins will allow a new type of content to be uploaded,processed, and displayed by Concerto. This sort of plugin will involve registration of the new Content type.

### Video Content
Concerto will support video uploads via  plugin, because approximately everyone wants them but we don't want to require the additional overhead of the ffmpeg setup for everyone by default.  This is also serving as the proof-of-concept for *content type* plugins.

## Functional Plugins
These plugins will load an additional directory tree over the existing one. In some cases, they may also copy files into the existing application directory tree (partials to add to forms. For these cases, care should be taken to remove those files upon plugin uninstallation.

### Plasma Burnout Prevention

Would modify of the background and/or position of a display in order to avoid burning the template into a Plasma display after many hours of use.

### Emergency Broadcast (EMS)

This plugin would allow for taking over all screens to display an emergency message. It should be highly configurable, allowing automated polling of a local system, but also allowing users with sufficient privileges to log in and post an alert.

This plugin would need to hook into the [[Frontend|Concerto Frontend]] settings action in order to replace the template and subscriptions of each screen when an emergency occured.


### Timed Events

This plugin would allow screen administrators to enable "alternate configurations" of their screens. This might include changing templates for special events, or switching to a dedicated feed during a particular period of time.

This plugin would need to hook into the [[Frontend|Concerto Frontend]] settings action in order to replace the template and subscriptions on screen for which it is enabled.

### Ordered Feeds

Basically, allow feed moderators to determine a pre-set order for content in their feed.

This would require getting into either the moderation view or a different view to allow a UI for changing the feed's order. The order would need to be stored either in a new table or in a new attribute on the Submission table. Finally, there would need to be a hook into the [[Frontend|Concerto Frontend]] timeline generator to decide the order for the content and define how to merge with other feeds appearing in the same field as this one.

### Hardware Management

For clients running the Concerto Hadrware Stack, this plugin will provide the ability to manage firmware updates, hardware configuration, and screen operation (on/off times, etc.). It will be an Engine that provides a number of controllers, and contains a model to represent a hardware computer.

This plugin is being developed as Concerto-Hardware on Github: https://github.com/concerto/concerto-hardware

# Plugin Installation

In general, plugins will be distributed as Gems. The following procedure outlines installation and initialization of a plugin.

1. The plugin must first be added to the Gemfile. If the gem is not installed system wide, bundler must be used to then install the Gem.
2. For some plugins, it next may be necessary to run a rake task or generator to add database migrations (which would then need to be applied, of course) or provide file structures.
3. Many plugins will be Rails Engines. When the application boots, the plugin will register itself with Concerto. A well-behaved plugin will not do anything else (extend classes, etc.) until prompted by concerto. Registration will tell Concerto several important things about the plugin:
* Whether there are routes that need to be mounted
* Any configuration options that should be made available through the Dashboard and saved in ConcertoConfiguration
* Any additional hooks that will be used throughout the application.

# Hooks needed for Plugins

Plugins will hook into the main application in a number of ways (this list is non-comprehensive):

* Configuration (that is, settings that can be managed through the dashboard)
* Routing (for controllers contained within the Engine)
* UI Authorization
* Menu Links
* Views (For example, linking to hardware management from the screen configuration page)
* Javascript/assets to be included in the frontend
* Models (For example, querying 

Comprehensive specs for integration points are forthcoming.