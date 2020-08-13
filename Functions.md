### `chatterbox_get_content(chatterbox, contentIndex)`

*Returns:* String, content with the given index

|Name          |Datatype                |Purpose                               |
|--------------|------------------------|--------------------------------------|
|`chatterbox`  |[chatterbox](Chatterbox)|The [chatterbox](Chatterbox) to target|
|`contentIndex`|integer                 |Content item to return                |

&nbsp;

&nbsp;

### `chatterbox_get_content_count()`

*Returns:* Integer, the total number of content strings in the given [chatterbox](Chatterbox)

|Name          |Datatype                |Purpose                               |
|--------------|------------------------|--------------------------------------|
|`chatterbox`  |[chatterbox](Chatterbox)|The [chatterbox](Chatterbox) to target|

&nbsp;

&nbsp;

### `chatterbox_get_option(chatterbox, optionIndex)`

*Returns:* String, option with the given index

|Name         |Datatype                |Purpose                               |
|-------------|------------------------|--------------------------------------|
|`chatterbox` |[chatterbox](Chatterbox)|The [chatterbox](Chatterbox) to target|
|`optionIndex`|integer                 |Option item to return                 |

&nbsp;

&nbsp;

### `chatterbox_get_option_count()`

*Returns:* Integer, the total number of option strings in the given [chatterbox](Chatterbox)

|Name          |Datatype                |Purpose                               |
|--------------|------------------------|--------------------------------------|
|`chatterbox`  |[chatterbox](Chatterbox)|The [chatterbox](Chatterbox) to target|

&nbsp;

&nbsp;

### `chatterbox_is_waiting()`

*Returns:* Boolean, whether the given [chatterbox](Chatterbox) is in a "waiting" state, either due to a Yarn `<<wait>>` command or singleton behaviour

|Name         |Datatype                |Purpose                               |
|-------------|------------------------|--------------------------------------|
|`chatterbox` |[chatterbox](Chatterbox)|The [chatterbox](Chatterbox) to target|

&nbsp;

&nbsp;

### `chatterbox_is_stopped()`

*Returns:* Boolean, whether a [chatterbox](Chatterbox) has stopped, either due to a `<<stop>>` command or because it has run out of content to display

|Name         |Datatype                |Purpose                               |
|-------------|------------------------|--------------------------------------|
|`chatterbox` |[chatterbox](Chatterbox)|The [chatterbox](Chatterbox) to target|