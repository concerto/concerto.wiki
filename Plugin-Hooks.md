**Hooks** are a Concerto feature that allows plugins to integrate with the frontend user interface. The integration may be as simple as adding a link to the plugin from a relevant view in Concerto, or involve more complicated data display and interaction.

There are two types of hooks: controller hooks and view hooks. Typically, these will be paired so that the controller hook will fetch any needed data, and the view hook can display that data. The code in the hooks always executes in the context of the main Concerto Application.

There are not many hooks in Concerto yet, but we will be adding them in places where it seems like they will be needed for plugins.

# Existing Hooks

## Screens Controller

* `:show` controller hook - takes place in the `screens#show` before rendering and auth. @screen is available.
* `:screen_details` view hook - takes place in the `screen#show` view and inserts code into the right-hand sidebar.
* `:destroy` controller hook - takes place in the `screen#destroy` method after auth, and is useful for deleteing related records from your plugin.

## Templates Controller

* `:show` controller hook - takes place in the `templates#show` before rendering and auth. @template is available.
* `:sidebar` view hook - takes place in the `templates#show` view and inserts code into the right-hand sidebar.
* `:template_details` view hook - takes place in the `template#show` view and inserts code into the bottom area under the author details.

## Screen Model

* `:effective_template` hook - takes place in the effective_template method and is used when a plugin has a need to influence which template should be the effective template for a screen.  The callback should set the @template variable, if it is not already set.  The screen instance is available as `self`.  The effective_template defaults to the screen's assigned template, if it is not set by a plugin.  Plugins should register `:before` and those that have a higher priority for determining the template should register the callback with the `:prepend` option. Plugins with ultimate authority over the template (such as an EMS plugin) should register `:after`.

## Template Model
* `:is_deletable` for influencing whether or not your plugin has a dependency that should prevent the deletion of a template.  If the @deletable value is true, your `:after` callback should set it false, if needed.
* `:screen_dependencies` for your plugin to indicate which screens this template is using so those screens can be reported as blocking the delete.  Add your screen model instances to @dependencies in your `:after` callback.  The screens are listed in the disabled delete button's tip.

## Frontend::ContentsController
* `:index` controller hook - takes place in the Frontend::ContentsController#index and is for influencing the content that will be displayed on the frontend screens.  In the `:after` callback, the @content variable is available and can be reset to the contents you want rendered.  The `auth!` call is made after your callback returns.  @screen, @field, and @subscriptions are available.

If you need a hook for a particular application, submit an Issue to this project.

# Defining Hooks in Concerto

## Defining controller hooks

Controller hooks sometimes correspond to actions, but they don't have to. Names are arbitrary, and there can be more than one per action/method. Further, the same hook could be called in multiple actions (for example if they share a partial).

At the top of the controller, inside the class declaration, where `before_filter` and the like would normally go, add the following two lines, where `:show` is the name of your new callback. If you have more than one callback in the controller, you can just put a comma-separated list after `define_callbacks`.

```ruby
  define_callbacks :show # controller callback for 'show' action
  ConcertoPlugin.install_callbacks(self) # Get the callbacks from plugins
```

Next, trigger the callback in the action where you would like it. Typically, this will be after fetching instance variables, so that the plugin can read them. Make sure it is before rendering, though!

```ruby
    run_callbacks :show # Run plugin hooks
```

## Defining View Hooks

These are even easier. In your view or partial, just add the following:

```ruby
    <%= ConcertoPlugin.render_view_hook self, :screen_details %>
```

Replace `:screen_details` with your new hook name. Hook names need to be unique within each controller (unless you want the same code to run in both places), but not globally.

# Hooking in from a Plugin

For details on the plugin side of things, see the [Plugin Development](Plugin Development) page.

It is important to note again that the Plugin hooks execute in the context of the main application, so it will be necessary to explicitly specify the routing helper or namespace when referring to things provided by the plugin. See the above link for more details.
