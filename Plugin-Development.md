This page covers the creation of a Concerto Plugin from scratch. For an overview of Concerto Plugins, see the [Concerto Plugins Page](Plugins).

An invaluable resource for creating Rails engines is the [official Rails Guide on the topic](http://guides.rubyonrails.org/engines.html). You may also like to refer to the [ConcertoHardware repository](https://github.com/concerto/concerto-hardware), which we are attempting to maintain as an exemplar Concerto Plugin.

## Creating a Plugin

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

## Adding Resources
A general case for engines includes providing resources, which may have a database table, a corresponding model, a corresponding controller, and a set of views which need routing to. This is just like generating a resource in a rails application.

You will need to run the rails command to do this. If you are working with bundled rather than system-wide resources, do something like this to run rails and rake tasks. We'll just refer to running the `rails` command below, so substitute as needed.

    export BUNDLE_GEMFILE=/path/to/concerto/Gemfile
    bundle exec rails <argument>

Now, to generate the resource.

     rails generate scaffold Post name:string body:text

This is a pretty familiar command. The resulting files are just like the output in a rails app, except that here everything is namespaced to the module for your engine (`MyPlugin` for example). Let's walk through each piece of the output and see what needs to be changed or modified. There are a couple of important subtleties!

### Routes

If you take a look at `config/routes.rb` in your engine, you'll notice that your route has been added to the engine.

```ruby
MyPlugin::Engine.routes.draw do
  resources :posts
end
```

However, this does not automatically add your routes to Concerto - the plugin will need to be mounted by Concerto first. Importantly, plugins must never modify or require modification of Concerto. Instead, we'll request the route through the plugin API. Open `lib/my_plugin/engine.rb`, and add a line like the following inside the `plugin_info_class.new` block (which we created in the _Creating a Plugin_ tutorial above).

```ruby
       add_route("myplugin", MyPlugin::Engine)
```

Now, when your plugin is enabled, your plugins routes will be mounted at `http://concerto_url/myplugin`. So posts will be available at `http://concerto_url/myplugin/posts`. You can use a standard `root :to => ` statement in your `routes.rb` file to place a view at `http://concerto_url/myplugin`.

### Migration

The table corresponding to your resource is created with the new migration file in `<timestamp>_create_my_plugin_posts.rb`. Note that your plugin's name has been included in the table name to avoid namespace conflicts with tables from Concerto or other plugins. Once your plugin is installed, and Concerto is restarted, this migration (and any others in db/migrate) will be automatically copied to the Concerto installation (with a new timestamp) and the migration will be run.

### Models, Controllers, and Views

Due to the isolated namespace, Models, Controllers, and Views work just like in any Rails app, very few special calls are needed. Note that everything is in the namespace MyPlugin, and hence lives in subdirectories called `my_plugin`. You can refer to Models from both the main app and your plugin.

**Link helpers** are a little bit of a special case. If you need to link to a controller in the main application, you will need to use the `main_app` routing helper. Here are three examples of how to do this from views:

```erb
<%= link_to 'Concerto home page', main_app.root_url %>
<%= link_to 'All Screens', main_app.screens_path %>
<%= link_to @screen.name, [main_app, @screen] %>
```

### Assets

Plugins can provide assets as well, but we haven't tried using them yet!

## Adding Configuration Objects
If your plugin has customizable parameters, Concerto can take care of storing and retrieving them for you.
TODO

## Adding Initialization Code

Rather than directly adding an initializer, Plugins should add their initialization code through the Concerto Plugin API. It will be run in the Concerto Plugins initializer as long as the plugin is enabled.

Open `lib/my_plugin/engine.rb`, and add a section like the following inside the `plugin_info_class.new` block (which we created in the _Creating a Plugin_ tutorial above).

```ruby
        # Some code to run at app boot
        init do
          Rails.logger.info "MyPlugin: Initialization code is running"
        end
```

You can put arbitrary code in the `init` block. There can only be one `init` block per engine. The code will be run in the root context, meaning that any references to classes in your plugin will need to explicitly reference them through the `MyPlugin::` namespace.

## Adding Hooks

Hooks allow your plugin to integrate with the main Concerto Interface. The hook architecture and the Concerto side of things is discussed on a [[separate page|Plugin Hooks]]. This section deals with how to attach to a Concerto hook from your plugin.

There are two types of hooks, controller hooks and view hooks. A common case would be to fetch some data at the controller stage using a controller hook, and then to display it somewhere in the Concerto UI using a view hook.

### Controller Hooks

TODO

### View Hooks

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

```erb
    <% if can? :update, @post %>
      (<%=link_to "edit", edit_post_path(@post) %>)
    <% end %>
```

Refer to the [CanCan documentation on this topic](https://github.com/ryanb/cancan/wiki/Checking-Abilities) for more examples.