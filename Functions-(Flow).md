### `chatterbox_goto(chatterbox, nodeTitle)`

*Returns:* N/A (`undefined`)

|Name        |Datatype                  |Purpose                                 |
|------------|--------------------------|----------------------------------------|
|`chatterbox`|[chatterbox](Chatterboxes)|The [chatterbox](Chatterboxes) to target|
|`nodeTitle` |string                    |Yarn node to jump to                    |

&nbsp;

&nbsp;

### `chatterbox_select(chatterbox, optionIndex)`

*Returns:* N/A (`undefined`)

|Name         |Datatype                  |Purpose                                                                                      |
|-------------|--------------------------|---------------------------------------------------------------------------------------------|
|`chatterbox` |[chatterbox](Chatterboxes)|The [chatterbox](Chatterboxes) to target                                                     |
|`optionIndex`|integer                   |Option to select, as detailed by [`chatterbox_get_option()`](Functions-(Getters)#chatterbox_get_option_count)|

&nbsp;

&nbsp;

### `chatterbox_continue(chatterbox)`

*Returns:* N/A (`undefined`)

|Name        |Datatype                |Purpose                               |
|------------|------------------------|--------------------------------------|
|`chatterbox`|[chatterbox](Chatterbox)|The [chatterbox](Chatterbox) to target|

Advances dialogue in a chatterbox that's "waiting", either due to a Yarn `<<wait>>` command or singleton behaviour.

&nbsp;

&nbsp;

### `chatterbox_is_waiting(chatterbox)`

*Returns:* Boolean, whether the given [chatterbox](Chatterbox) is in a "waiting" state, either due to a Yarn `<<wait>>` command or singleton behaviour

|Name         |Datatype                |Purpose                               |
|-------------|------------------------|--------------------------------------|
|`chatterbox` |[chatterbox](Chatterbox)|The [chatterbox](Chatterbox) to target|

&nbsp;

&nbsp;

### `chatterbox_is_stopped(chatterbox)`

*Returns:* Boolean, whether a [chatterbox](Chatterbox) has stopped, either due to a `<<stop>>` command or because it has run out of content to display

|Name         |Datatype                |Purpose                               |
|-------------|------------------------|--------------------------------------|
|`chatterbox` |[chatterbox](Chatterbox)|The [chatterbox](Chatterbox) to target|