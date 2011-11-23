To make sure that Concerto is both flexible and uncluttered, some functionality not directly related to the general case of putting content on screens will be relegated to plugins. "Plugin" is a pretty broad term, but for us really does mean any piece of code or content that extends Concerto's functionality.


# Potential Plugins

_If you have any ideas for something that might make a useful plugin, please list below even if you think it is kind of far-out. This way, we can make sure that the architecture is as flexible as it will need to be._

## Emergency Broadcast (EMS)

This plugin would allow for taking over all screens to display an emergency message. It should be highly configurable, allowing automated polling of a local system, but also allowing users with sufficient privileges to log in and post an alert.

This plugin would need to hook into the [[Frontend|Concerto Frontend]] settings action in order to replace the template and subscriptions of each screen when an emergency occured.

## Timed Events

This plugin would allow screen administrators to enable "alternate configurations" of their screens. This might include changing templates for special events, or switching to a dedicated feed during a particular period of time.

This plugin would need to hook into the [[Frontend|Concerto Frontend]] settings action in order to replace the template and subscriptions on screen for which it is enabled.

## Plasma Burnout Prevention

Would modify of the background and/or position of a display in order to avoid burning the template into a Plasma display after many hours of use.

## Extra Content Packs

Plugins might provide a convenient way to package and distribute templates and backgrounds.