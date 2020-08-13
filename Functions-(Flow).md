### `chatterbox_goto(chatterbox, nodeTitle)`

*Returns:* N/A (`undefined`)

|Name        |Datatype                  |Purpose                                 |
|------------|--------------------------|----------------------------------------|
|`chatterbox`|[chatterbox](Chatterboxes)|The [chatterbox](Chatterboxes) to target|
|`nodeTitle` |string                    |Yarn node to jump to                    |

This function jumps to a specific node in a [source file](Source-Files).

&nbsp;

&nbsp;

### `chatterbox_select(chatterbox, optionIndex)`

*Returns:* N/A (`undefined`)

|Name         |Datatype                  |Purpose                                                                                      |
|-------------|--------------------------|---------------------------------------------------------------------------------------------|
|`chatterbox` |[chatterbox](Chatterboxes)|The [chatterbox](Chatterboxes) to target                                                     |
|`optionIndex`|integer                   |Option to select, as detailed by [`chatterbox_get_option()`](https://github.com/JujuAdams/Chatterbox/wiki/Functions-(Getters)#chatterbox_get_optionchatterbox-optionindex)|

This function selects an option, either defined by a Yarn shortcut (`->`) or a Yarn option (`[[text|node]]`).

&nbsp;

&nbsp;

### `chatterbox_continue(chatterbox)`

*Returns:* N/A (`undefined`)

|Name        |Datatype                  |Purpose                                 |
|------------|--------------------------|----------------------------------------|
|`chatterbox`|[chatterbox](Chatterboxes)|The [chatterbox](Chatterboxes) to target|

Advances dialogue in a chatterbox that's "waiting", either due to a Yarn `<<wait>>` command or singleton behaviour.

&nbsp;

&nbsp;

### `chatterbox_is_waiting(chatterbox)`

*Returns:* Boolean, whether the given [chatterbox](Chatterboxes) is in a "waiting" state, either due to a Yarn `<<wait>>` command or singleton behaviour

|Name         |Datatype                  |Purpose                                 |
|-------------|--------------------------|----------------------------------------|
|`chatterbox` |[chatterbox](Chatterboxes)|The [chatterbox](Chatterboxes) to target|

&nbsp;

&nbsp;

### `chatterbox_is_stopped(chatterbox)`

*Returns:* Boolean, whether a [chatterbox](Chatterboxes) has stopped, either due to a `<<stop>>` command or because it has run out of content to display

|Name         |Datatype                  |Purpose                                 |
|-------------|--------------------------|----------------------------------------|
|`chatterbox` |[chatterbox](Chatterboxes)|The [chatterbox](Chatterboxes) to target|