Regardless of what type of Aspect you are working with, they all share some common properties.

## Aspect properties
```
$aspect->aspect_type    <- (int) the $id of the AspectType which this is an instance of.
$aspect->title          <- (string) the title of this aspect.
$aspect->aspect_data    <- (string) the main data field of the aspect. Stored as longtext.
$aspect->aspect_notes   <- (string) metadata associated with this aspect. Stored as JSON-formatted text.
$aspect->aspect_source  <- (string) metadata about where this aspect came from. (e.g., API, reference, etc.)
$aspect->hidden         <- (bool) If true, aspect is not displayed.
$aspect->folded         <- (bool) If true, this aspect is folded up. If not, it's displayed normally.
$aspect->display_weight <- (int) The relative weight of the aspect, used for sorting the display.
$aspect->last_parsed    <- (datetime) The last time this aspect's `parse()` function ran successfully.
$aspect->editable       <- (bool) If true, this aspect is editable. If false, it's locked.
```
