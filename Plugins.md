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

# Plugin Architecture

Concerto Plugins are mountable Rails Engines that have isolated namespaces. Plugins are managed by the ConcertoPlugin model in Concerto.

In order to communicate configuration details back to the main application, plugins customize a PluginInfo object with the following information.

* Initialization tasks to be run at boot if the plugin is enabled
* Routing (for controllers contained within the Engine)
* View and Controller Hooks (For example, linking to hardware management from the screen configuration page)
* Configuration Objects (that is, settings that can be managed through the dashboard)

In addition, plugins are able to access the classes of the main application to perform other important tasks:
* Models (For example, querying Screen information)
* Authentication (Using and adding to the main application's rules)
* Use Concerto's layout template

The following functionality has also been proposed, but is not implemented yet:
* Javascript/assets to be included in the frontend
* Menu Links

The interface between Concerto and the plugins is kept as lean as possible to prevent potential interference between the two. For best results, Concerto Plugins should avoid doing any of the following:
* Monkey Patching any Concerto Classes
* Monkey Patching Rails
* Interacting directly with the Rails object
* Adding their own initializers outside of the PluginInfo class
* Providing classes or modules outside of the plugin's root module

# Plugin Development

An invaluable resource for creating Rails engines is the [official Rails Guide on the topic](http://guides.rubyonrails.org/engines.html). You may also like to refer to the [ConcertoHardware repository](https://github.com/concerto/concerto-hardware), which we are attempting to maintain as an exemplar Concerto Plugin.

## Creating a plugin

Let's create a plugin called MyPlugin. Start with the following command.

    rails plugin new my_plugin --mountable.

Note that you need to have the rails gem accessible to run this command. If you only have Concerto's gems installed to concerto/vendor/bundle, you can do the following:

    export BUNDLE_GEMFILE=/path/to/concerto/Gemfile
    bundle exec rails plugin new my_plugin --mountable

Now we need to make some quick modifications. Go into the my_plugin directory, and open `app/controllers/my_plugin/application_controller.rb`. Rather than inheriting from `ActionController::Base`, it is preferable to inherit from Concerto's application controller. This makes Concerto's layout and authorization methods available to your engine's controllers. It should now look like this:

```ruby
module MyPlugin
  class ApplicationController < ::ApplicationController
  end
end
```

Next, go into `lib/my_plugin/engine.rb`. It is usually desirable to add a short engine name, so insert the following after the `isolate_namespace` line:

```ruby
    engine_name 'hardware'
```
In the same file, we need to provide a way for Concerto to read back plugin information. Within the Engine class, add the following code (just a stub for now):

```ruby
    # Define plugin information for the Concerto application to read.
    # Do not modify @plugin_info outside of this static configuration block.
    def plugin_info(plugin_info_class)
      @plugin_info ||= plugin_info_class.new do
        # We will add configuration options here as needed.
      end # plugin_info intializer
    end # plugin_info
```

Before you go on, this is a good time for some housekeeping. As desired:
* Edit my_plugin.gemspec to include your name and a valid email address
* Update any license info. Rails drops in the MIT license by default, but Concerto tends to use the Apache License, Version 2.0.
* If you will be using version control, initialize your repository and make the initial commit

## Adding resources
A general case for engines includes providing resources, which may have a database table, a corresponding model, a corresponding controller, and a set of views which need routing to.
TODO

## Adding Configuration objects
If your plugin has customizable parameters, Concerto can take care of storing and retrieving them for you.
TODO