To make sure that Concerto is both flexible and uncluttered, some functionality not directly related to the general case of putting content on screens will be relegated to plugins. Concerto Plugins are Rails Engines with a defined set of properties that allow them to integrate with the Concerto application.

See also the [full listing](Plugins List) of existing and proposed plugins is available.

# Plugin Installation

In general, plugins will be distributed as Gems. The following procedure uses Concerto's built-in plugin installation process to install the gem.

1. Log in to Concerto as an administrator and navigate to /concerto_plugins.
2. Click New Concerto Plugin, and enter the plugin details.
* If installing a released version, simply enter a readable name for the plugin, the plugin's module name, and the name of the gem.
* If the plugin is not marked as enabled, it will be installed but unusable until it is enabled.
* If installing a development version, you may change the source to "git" or "Filesystem", and enter the appropriate address.
3. Restart the web server.
4. If this fails, try running `bundle install` from Concerto's install directory, and restarting the webserver when complete.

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