We're using the Rails Internationalization API.  This article is going to focus on the views.  For the controllers, all of the translations can be found [for en] in the config/locales/controllers/en.yml.  

In the views we are using "Lazy Lookups".  Therefore most translation strings are in the config/locales/views/_viewname_/en.yml. Most application wide definitions (such as common actions) are located in config/locales/en.yml.

## Common Actions
Some views include 'All _models_' in the header, or a button for 'Update _model_', etc.  These instances now are using interpolation in the definitions and look like this example from the users/show_header partial:

```
<h1 class="default-padding">
  <%= link_to t(:all_model, :model => User.model_name.human.pluralize), users_path %> &gt;
  <%= @user.name %>
</h1>
```

You can see that we are passing in the name of the model and pluralizing it (for the title).  And for the button example: 

```
  <div class="submit_bar actions">
    <%= f.submit t(:update_model, :model => Group.model_name.human), :class => "btn primary" %>
  </div>
```

We've got the human name of that model changed to just 'plugin' via the active record override like this:

```
en:
  activerecord:
    models:
      concerto_plugin: 'Plugin'
```

When reporting errors, we are using the downcased name like so:

```
<h4><b><%= pluralize(@concerto_plugin.errors.count, t(:error)) %> <%= t(:prohibited_save, :model => ConcertoPlugin.model_name.human.downcase) %></b></h4>
```

##Locally Scoped Definitions
The local-to-the-view/partial scoped definitions are referred to with the lazy lookup like this 'No Pending Content' example:

```
  <% if can? :create, Content %><%= t('.no_pending_content') %><% end %>
```

## Organization
Inside the view's locale file, you'll see that it is set up with no global definitions:

```
en:
  blah: 'blah blah blah'
```

Instead, it's all laid out like the lazy lookup section dictates.  The only variance to this is that the definitions that are "scoped" to the view instead of just the partial are located immediately under the _viewname_ entry before the _partialname_ entries, like the submission status entries in the example below.

```
en:
  feeds:
    # status of submissions
    active: 'Active'
    denied: 'Denied'
    expired: 'Expired'
    future: 'Future'
    pending: 'Pending'
    approved: 'Approved'
    orphaned: 'Orphaned'

    no_feeds: "There are no feeds in the system that you can submit content to.  Please contact your system administrator for more information."

    index:
      belong_to_groups: 'Belong To Groups'
      my_concerto: 'My Concerto'
      network_vitals: 'Network Vitals'
      new_content_today: 'New Content Submitted Today'
```

The status can then be referenced with the _viewname's_ scope, like this:

```
  <%= t('feeds.active') %>
```