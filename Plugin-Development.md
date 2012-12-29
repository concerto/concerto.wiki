This page covers the creation of a Concerto Plugin from scratch. For an overview of Concerto Plugins, see the [Concerto Plugins Page](Plugins).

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

## Adding Authorization
Authentication comes built-in: the current accessor is stored in `current_user` and is accessible the same way it would be in the main application.

The main application's authorization rules also come built-in. You can check, for example, whether the current user is allowed to edit a particular screen just like if you were in the main Concerto app.

In addition, you will likely need to protect resources served up by your plugin. To add custom authorization rules, open a new file at `my_plugin/app/models/my_plugin.rb`. Use this file to extend Concerto's ability class into a new class for your own controller. For a very simple example:

```ruby
module ConcertoHardware
  # The enigne's Ability class simply extends the existing Ability
  # class for the application. We rely on the fact that it already
  # includes CanCan::Ability.
  class Ability < ::Ability
    def initialize(accessor)
      super # Get the main application's rules
      # Note the inherited rules give Admins rights to manage everything

      # For now lets make all Players readable
      can :read, Player
    end
  end # class Ability
end # module ConcertoHardware
```

You can look at Concerto's Ability.rb for more ideas on adding more complicated rules to target specific users and groups.

The rules defined here will be available to your views, view hooks, and controllers (though not controller hooks). They are not available to the main application.

To add authorization to a controller, add the `auth!` method into all of the actions after fetching the resources, just like you would do in a normal Concerto controller.

To add authorization to a View, or a partial which will be included as a view hook, simply proceed as you normally would with CanCan. For example, in a view,

```ruby
    <% if can? :update, @post %>
      (<%=link_to "edit", edit_post_path(@post) %>)
    <% end %>
```

Refer to the [CanCan documentation on this topic](https://github.com/ryanb/cancan/wiki/Checking-Abilities) for more examples.